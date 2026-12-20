# AI Agent Architecture: Design Patterns, Production Structure & Security

## 1. The 5 Core Architectural Layers
- API & Gateway Layer (api/): Handles authentication, rate limiting, streaming responses (SSE/WebSockets), and request validation via FastAPI before anything reaches the agent.
- Orchestration & Core Logic (agent/): The brain of the system.
  * agent.py: Defines the agent graph/workflow, system prompts, and routing logic (e.g., deciding whether to call a tool, ask a clarifying question, or respond directly).
  * executor.py: Runs the ReAct loop (think → act → observe → repeat) with hard limits like max_iterations and timeouts so the agent never gets stuck in an infinite loop.
  * state.py: A strict schema (TypedDict or Pydantic) tracking the current conversation messages, intermediate tool outputs, retry counts, and user context.
- Memory Layer (memory/):
  * Short-term (Working): Conversation thread history stored in Redis or PostgreSQL (checkpointer).
  * Long-term (Semantic): Vector database (e.g., pgvector, Qdrant, Pinecone) for retrieving past preferences or domain knowledge (RAG).
- Tools & Integration Layer (tools/): Stateless, typed Python functions or MCP (Model Context Protocol) servers that connect the agent to external APIs, SQL databases, 
  or internal microservices.
- Guardrails & Observability (observability/): 
  * Input/Output Guardrails: Blocks prompt injections, redacts PII, and validates structured outputs before returning them to the user.
  * Tracing & Evals: Logs every LLM call, token cost, latency, and tool argument using tools like LangSmith, Arize Phoenix, or OpenTelemetry.

## 2. Choosing the Right Agent Architecture Pattern

Choose the simplest architecture that meets your requirements. Start with a single agent and introduce more complex patterns
only when the task requires additional capabilities.

| Pattern | Best For | Example |
|---------|----------|---------|
| Single ReAct Agent | Straightforward tasks requiring reasoning and tool execution. | A customer support agent that checks order status using APIs. |
| Router + Specialists | Applications handling different types of requests that require specialised agents, prompts, or tools. | A router directs billing questions to a Billing Agent and technical issues to a Support Agent. |
| Supervisor / Multi-Agent | Complex workflows requiring coordination between multiple specialised agents. | A Supervisor delegates research, coding, and review tasks to separate agents and combines their results. |
| Human-in-the-Loop (HITL) | Workflows involving sensitive or high-risk actions that require human approval. Can be combined with other patterns. | An agent requests approval before issuing refunds, modifying databases, or sending emails. |

### Key Considerations

- **Start Simple:** Use a Single ReAct Agent when one agent can handle the required tasks.
- **Introduce Routing:** Use Router + Specialists when different requests require distinct capabilities.
- **Add Coordination:** Use Supervisor / Multi-Agent when tasks require collaboration between multiple specialised agents.
- **Enforce Human Approval:** Incorporate HITL when actions require explicit authorisation before execution.

> **Design Principle:** Avoid unnecessary multi-agent complexity.
> Choose an architecture based on task requirements, tool usage,
> security considerations, and operational complexity.

## 3. Architecture Design:
```mermaid
flowchart TD
    User(["User / Client"])

    subgraph API["api/ — Gateway & Access Layer"]
        Main["main.py<br/>(FastAPI, Auth Middleware, Rate Limits)"]
        Auth["auth.py<br/>(JWT / OAuth / API Key)"]
        Routes["routes.py<br/>(/chat, /stream, /approve, /feedback)"]
    end

    subgraph Guardrails["guardrails/ — Boundary Safety"]
        InCheck["input_checks.py<br/>(Prompt Injection, Cost/Rate Checks)"]
        OutCheck["output_checks.py<br/>(PII Redaction, Schema Validation)"]
    end

    subgraph Agent["agent/ — Core Orchestration & Patterns"]
        State["state.py<br/>(user_id, role permissions, context)"]
        Router["router.py<br/>(Classifies Intent)"]
        Supervisor["supervisor.py<br/>(Splits Tasks & Aggregates)"]
        Executor["agent.py / executor.py<br/>(ReAct Loop, Retries, max_steps)"]
        Evaluator["evaluator.py<br/>(Reflection & Quality Loop)"]
        HITL["hitl.py<br/>(Approval Gate)"]
        Prompts["prompts/<br/>(router.md, supervisor.md, evaluator.md)"]

        subgraph SubAgents["sub_agents/"]
            Research["research.py<br/>(Search / RAG)"]
            Code["code.py<br/>(Code Gen / Exec)"]
            Review["review.py<br/>(Review / QA)"]
        end
    end

    subgraph Memory["memory/ — Persistence"]
        ShortTerm["short_term.py<br/>(Redis / Postgres Checkpointer)"]
        LongTerm["long_term.py<br/>(Vector DB / RAG, tenant_id ACL)"]
    end

    subgraph Tools["tools/ — Integrations & MCP"]
        Registry["registry.py<br/>(RBAC Filter & Schema Validation)"]
        MCP["mcp_client.py<br/>(MCP Servers, Scoped Tokens)"]
        OrderTool["order_lookup.py<br/>(Typed Local Tools)"]
    end

    subgraph Models["models/ — AI Model Wrappers"]
        LLM["llm_client.py<br/>(Routing, Retries, Fallbacks)"]
        Embed["embeddings.py<br/>(Embedding Model Wrapper)"]
    end

    subgraph Obs["utils/ & logs/ — Observability & Audit"]
        Tracing["observability.py<br/>(LangSmith / OpenTelemetry)"]
        Logs["logs/<br/>(Audit Trails)"]
    end

    %% Request Flow
    User --> Main
    Main --> Auth --> Routes
    Routes --> InCheck
    InCheck --> State
    State --> Router

    %% Routing & Multi-Agent Flow
    Router -->|"Simple / Direct"| Executor
    Router -->|"Complex / Multi-step"| Supervisor
    Supervisor --> Research & Code & Review
    Research & Code & Review --> Executor
    Prompts -.-> Router & Supervisor & Evaluator

    %% Evaluation & HITL
    Executor -->|"High-risk action"| HITL
    HITL -.->|"Pauses for /approve"| Routes
    HITL -->|"Approved"| Registry
    Executor --> Evaluator
    Evaluator -->|"Needs revision"| Executor
    Evaluator -->|"Passed"| OutCheck
    OutCheck --> User

    %% Memory Connections
    Routes <-->|"Session history"| ShortTerm
    Research <-->|"RAG context"| LongTerm
    LongTerm --> Embed

    %% Tools & Models
    Executor --> Registry
    Registry --> MCP & OrderTool
    Router & Supervisor & Executor & Evaluator --> LLM

    %% Observability
    Agent & Tools & Models -.-> Tracing
    Tracing -.-> Logs
```

## 4. Production level agent structure:
```
ai-agent-service/
├── README.md                # Project overview, setup, usage, and examples
├── requirements.txt         # Python dependencies (or pyproject.toml)
├── .env                     # Local secrets (use a Secrets Manager in prod)
├── .gitignore               # Files and folders ignored by Git
├── docker-compose.yml       # Optional: Run DB, Redis, Vector DB, etc. It is orchestration layer for containers.
│   
├── api/
│   ├── main.py              # FastAPI app & health checks, Auth middleware, rate limits
│   ├── auth.py              # ← JWT / OAuth / API key verification
│   └── routes.py            # /chat, /stream, /approve (HITL), /feedback endpoints
│   
├── agent/
│   ├── agent.py             # Main graph/workflow definition
│   ├── executor.py          # Loop runner, retries, max_steps guard
│   ├── evaluator.py         # [Reflection / Evaluator-Optimizer] Evaluator scores the output against clear criteria, feedback loop on until it passes
│   ├── state.py             # Pydantic / TypedDict state schema, carries verified user_id & role permissions
│   ├── router.py            # [Router] Classifies request/intent → send it to the best agent/path/model for the job
│   ├── supervisor.py        # [Supervisor] Splits tasks (e.g., Research, Code, Review) & aggregates results at the end
│   ├── hitl.py              # [Human-in-the-Loop] Approval gate for high-risk actions
│   │
│   ├── sub_agents/          # Specialists invoked by Router or Supervisor
│   │   ├── research.py      # Search / RAG specialist agent
│   │   ├── code.py          # Code generation / execution specialist
│   │   └── review.py        # Review / QA specialist
│   │
│   └── prompts/             # Versioned system prompts (.yaml / .md)
│       ├── router.md
│       ├── supervisor.md
│       └── evaluator.md
│   
├── memory/
│   ├── short_term.py        # Redis / Postgres session checkpointer and scoped by user_id / session_id
│   └── long_term.py         # Vector DB retriever (RAG) and filtered by tenant_id / ACL metadata
│   
├── tools/
│   ├── registry.py          # Binds local tools + MCP tools to agents & schema validation & RBAC tool filtering
│   ├── mcp_client.py        # [Tool Use / MCP] Connects to MCP servers & Least-privilege scoped API/DB tokens
│   └── order_lookup.py      # Individual typed tool modules
│   
├── guardrails/
│   ├── input_checks.py      # Prompt injection & rate/cost budget checks
│   └── output_checks.py     # PII redaction & structured schema validation
│   
├── models/
│   ├── llm_client.py        # Model wrapper (routing, retries, fallbacks)
│   └── embeddings.py        # Embedding model wrapper (OpenAI, Cohere, local, etc.)
│   
├── utils/
|   └── observability.py     # LangSmith / OpenTelemetry tracing
│   
├── tests/
│   └── evals/               # Golden dataset & regression evals
│   
├── data/
│   ├── example.json
│   └── knowledge_base/
│   
└── logs/                    # Audit logs (who called what tool & when)
```

## 5. Directory & File Descriptions:

| Path | Description |
| :--- | :--- |
| `README.md` | Project overview, setup, usage, and examples. |
| `requirements.txt` | Python dependencies (or `pyproject.toml`). |
| `.env` | Local secrets (use a Secrets Manager in prod; never commit to Git). |
| `.gitignore` | Files and folders ignored by Git. |
| `docker-compose.yml` | Optional: Run supporting services like DB, Redis, Vector DB, etc. |
| `api/` | API layer that exposes the agent to clients. |
| `api/main.py` | FastAPI app initialization, health checks, auth middleware, and rate limits. |
| `api/auth.py` | JWT / OAuth / API key verification. |
| `api/routes.py` | Endpoints for `/chat`, `/stream`, `/approve` (HITL), and `/feedback`. |
| `agent/` | Core agent orchestration, reasoning loops, state, and prompts. |
| `agent/agent.py` | Main graph/workflow definition. |
| `agent/executor.py` | Loop runner handling retries, timeouts, and `max_steps` guards. |
| `agent/evaluator.py` | `[Reflection / Evaluator-Optimizer]` Scores output against clear criteria and loops until it passes. |
| `agent/state.py` | Pydantic / TypedDict state schema carrying verified `user_id` and role permissions. |
| `agent/router.py` | `[Router]` Classifies request/intent and sends it to the best agent, path, or model. |
| `agent/supervisor.py` | `[Supervisor]` Splits tasks (e.g., Research, Code, Review) and aggregates results. |
| `agent/hitl.py` | `[Human-in-the-Loop]` Approval gate for high-risk actions. |
| `agent/sub_agents/` | Specialist agents invoked by the Router or Supervisor. |
| `agent/sub_agents/research.py` | Search / RAG specialist agent. |
| `agent/sub_agents/code.py` | Code generation / execution specialist agent. |
| `agent/sub_agents/review.py` | Review / QA specialist agent. |
| `agent/prompts/` | Versioned system prompts (`.yaml` / `.md`), including `router.md`, `supervisor.md`, and `evaluator.md`. |
| `memory/` | Short-term and long-term memory persistence. |
| `memory/short_term.py` | Redis / Postgres session checkpointer, scoped by `user_id` / `session_id`. |
| `memory/long_term.py` | Vector DB retriever (RAG), filtered by `tenant_id` / ACL metadata. |
| `tools/` | Tool integrations, MCP clients, and schema binding. |
| `tools/registry.py` | Binds local tools + MCP tools to agents with schema validation and RBAC tool filtering. |
| `tools/mcp_client.py` | `[Tool Use / MCP]` Connects to MCP servers with least-privilege scoped tokens. |
| `tools/order_lookup.py` | Individual typed tool modules (e.g., order tracking lookup). |
| `guardrails/` | Safety, cost, and data validation checks at the boundaries. |
| `guardrails/input_checks.py` | Prompt injection detection and rate/cost budget checks. |
| `guardrails/output_checks.py` | PII redaction and structured schema validation. |
| `models/` | Centralized wrappers for AI models. |
| `models/llm_client.py` | LLM wrapper handling routing, retries, and fallbacks. |
| `models/embeddings.py` | Embedding model wrapper (OpenAI, Cohere, local, etc.). |
| `utils/` | Shared helpers and observability utilities. |
| `utils/observability.py` | LangSmith / OpenTelemetry tracing. |
| `tests/` | Testing and evaluation suites. |
| `tests/evals/` | Golden dataset and regression evals. |
| `data/` | Sample data (`example.json`) and `knowledge_base/` documents. |
| `logs/` | Audit logs (who called what tool & when). |

## 6. Agent Security: It can't be achieved in 1 step or 1 layer. Security of agent is a multi layer architecture.
  - API & User Access Layer (api/): 
    * Authentication & Authorization (api/auth.py or middleware in api/main.py): Verifies who the user is (JWT, OAuth2, API keys) and extracts their user_id, role, 
    and tenant_id before the request ever reaches the agent.
    * Rate Limiting: Prevents abuse and token-exhaustion attacks per user or IP.
  - Guardrails & Policy Layer (guardrails/):
    * guardrails/input_checks.py: Detects prompt injections, jailbreaks, and enforces budget/cost limits per request.
    * guardrails/output_checks.py: Redacts PII (emails, credit cards, tokens) and ensures the final response matches your strict schema before leaving the server.
  - Agent & Action Authorization (agent/)
    * Context Propagation (agent/state.py): Carries the verified user_id and permissions down through the workflow state so the LLM never gets to claim who the user is—code enforces it.
    * Tool Access Control (agent/router.py / agent/supervisor.py): Only binds the tools a user's role is allowed to call (RBAC). If a regular customer chats with the order agent, admin refund 
    tools are never even passed to the model.
    * Human-in-the-Loop (agent/hitl.py): Pauses high-risk actions (deleting data, sending money, modifying accounts) for explicit approval before executing.
  - Tool & Data Access Layer (tools/ & memory/)
    * tools/registry.py & tools/mcp_client.py: Enforces least-privilege credentials and scopes when calling external APIs, databases, 
    or MCP servers (e.g., passing the user's scoped token rather than a global admin key, and validating tool arguments with Pydantic).
  - memory/short_term.py & memory/long_term.py: Applies tenant/user isolation (row-level filters in Postgres or metadata filters in the Vector DB) 
  so one user can never retrieve another user's chat history or private documents via RAG.
  - Secrets & Audit Logging (Root & utils/)
    * Secrets Management (.env / Cloud Vault): API keys, DB passwords, and signing secrets stay out of source code and Git (.gitignore), 
    loaded in production via a secrets manager (AWS Secrets Manager, GCP Secret Manager, etc.).
  - Audit Trails (utils/observability.py): Logs who triggered which tool, with what arguments, and what the result was—essential for security reviews and debugging.

## 7. When we need embeddings in Agentic AI world

### What the LLM Knows vs. What It Has Access To

An LLM generates answers based on:
- The text provided in its prompt (**context window**).
- Its general training data.

**Embeddings** help find the right pieces of your private or large datasets to include in the prompt, allowing the LLM to generate more accurate, context-aware answers.

Below are the scenarios where embeddings are particularly useful.

---

### 7.1. Large Private Knowledge Bases (Too Big for the Prompt)

**Problem:**

If your company has 500 PDFs, product manuals, HR policies, or legal contracts, you cannot paste all of them into the prompt for every question.

Doing so would:
- Exceed the LLM's context window limits.
- Increase token usage and cost.
- Slow down response generation.

**How Embeddings Help:**

1. Split documents into smaller chunks.
2. Generate embeddings for each chunk.
3. Store the embeddings in a **Vector Database** (e.g., `memory/long_term.py`).
4. When a user asks a question, generate an embedding for the query.
5. Retrieve the **top 3–5 most relevant chunks**.
6. Pass those chunks to the LLM as context.

This approach is commonly known as **Retrieval-Augmented Generation (RAG)**.

---

### 7.2. Semantic Search (Matching Meaning, Not Exact Words)

**Problem:**

Traditional keyword search (e.g., `Ctrl+F` or SQL `LIKE`) relies on matching specific words.

It may fail when the user's question uses different wording from the document.

**Example:**

- **User Question:** "Can I get my money back if it breaks?"
- **Document Title:** "Return & Warranty Eligibility"

The document may never contain the exact phrase "money back".

**How Embeddings Help:**

1. Convert the user's question into a vector.
2. Convert the document content into vectors.
3. Compare vectors using similarity measures (e.g., cosine similarity).
4. Retrieve documents that are semantically similar to the question.

Embeddings capture **semantic meaning rather than exact keyword matches**.

This allows the agent to find relevant information even when the wording differs.

---

### 7.3. Long-Term Agent Memory (Across Weeks or Months)

**Problem:**

If a customer chats with an agent today and returns three months later, loading thousands of lines of conversation history into every prompt is inefficient.

It increases:
- Token consumption.
- Processing costs.
- Response latency.

**How Embeddings Help:**

1. Store important conversation summaries or user preferences.
2. Generate embeddings for those memories.
3. Save them in a vector database.
4. When the user returns, retrieve only the memories relevant to the current conversation.

**Example:**

**User:** "Like the blue jacket I asked about before."

The agent searches its long-term memory and retrieves the previous conversation about the blue jacket.

This enables the agent to maintain context without loading the entire conversation history.

---

### 7.4. Routing & Tool Selection (When You Have Hundreds of Tools)

**Problem:**

If an agent has only five tools, such as:
- `order_lookup`
- `refund`
- `cancel`
- `track_order`
- `customer_support`

You can provide all five tool descriptions directly to the LLM.

However, an enterprise agent may have **200+ tools or APIs**.

Passing every tool description to the LLM can:
- Consume unnecessary tokens.
- Increase costs.
- Make tool selection more difficult.

**How Embeddings Help:**

1. Generate embeddings for each tool's description.
2. Store them in a vector database.
3. Convert the user's request into an embedding.
4. Retrieve the **top 3–5 most relevant tools**.
5. Provide only those shortlisted tools to the LLM.
6. Let the LLM select and invoke the appropriate tool.

This approach is often called **semantic tool retrieval**.

> **Note:** Embeddings help shortlist relevant tools. The LLM still decides which tool to invoke based on the user's request and the available tool definitions.

---

### 7.5. Duplicate Detection, Clustering & Recommendations

**Problem:**

Agents may need to compare large numbers of items to identify similarities.

Examples include:
- Finding similar historical support tickets.
- Recommending related products.
- Detecting duplicate customer questions.
- Identifying whether a question has already been answered in an FAQ.
- Grouping similar documents or customer queries.

Using an LLM to compare every possible pair can be expensive and inefficient.

**How Embeddings Help:**

1. Generate embeddings for each item.
2. Represent each item as a numerical vector.
3. Compare vectors using similarity measures.
4. Identify items with similar meanings or characteristics.

**Example:**

A user submits a support ticket:

> "My payment went through twice."

The system can retrieve similar historical tickets, such as:

- "I was charged two times."
- "Duplicate transaction on my credit card."
- "Payment processed twice."

Even though the wording differs, embeddings can identify their semantic similarity.

This makes embeddings useful for:
- **Semantic similarity search**
- **Duplicate detection**
- **Document clustering**
- **Content-based recommendations**

---

### 7.6. Key Takeaway

**Embeddings are useful when an agent needs to find, retrieve, compare, or organise information based on meaning rather than exact words.**

| Scenario | Why Embeddings Help |
|----------|---------------------|
| Large Knowledge Bases | Retrieve relevant document chunks without loading everything into the prompt. |
| Semantic Search | Find information based on meaning rather than exact keyword matches. |
| Long-Term Agent Memory | Retrieve relevant memories from previous conversations. |
| Tool Selection | Shortlist relevant tools from hundreds of available APIs. |
| Duplicate Detection | Identify semantically similar records or questions. |
| Clustering | Group related documents, queries, or items. |
| Recommendations | Find similar content or products based on semantic characteristics. |

> **Important:** Not every AI agent requires embeddings.
>
> If an agent has a small amount of context, a few tools, or simple deterministic workflows, embeddings may introduce unnecessary complexity.
>
> Embeddings become valuable when **semantic retrieval, similarity matching, or scalable access to large datasets** is required.

### Simple Rule of Thumb: When Do We Need Embeddings?

| Agent Requirement | Need Embeddings? |
|-------------------|------------------|
| Call an API | ❌ No |
| Execute Python code | ❌ No |
| Query a SQL database | ❌ Not necessarily |
| Reason through multiple steps | ❌ No |
| Use five predefined tools | ❌ No |
| Search thousands of documents semantically | ✅ Usually useful |
| Retrieve relevant conversational memories | ✅ Often useful |
| Select from hundreds of tools | ✅ Potentially useful |
| Find semantically similar articles | ✅ Often useful |

### Just remember this distinction:

Agentic AI is about decision-making and taking actions. Embeddings are an optional capability that helps agents retrieve and compare information.

An agent can exist without embeddings, and embeddings can be used without an agent.
