# Snowflake Cortex AI Agent: Configuration and Overview

## Introduction

To create an AI agent in Snowflake using Cortex AI, it is important to understand the key components involved in configuring, managing, evaluating, and monitoring the agent.

Snowflake Cortex AI Agent development can be divided into **six main areas**:

1. Overview
2. Configuration
3. Access
4. Evaluations
5. Observability
6. Preview

---

## 1. Overview

The **Overview** section provides a high-level summary of the agent.

It helps users understand:

- What the agent is designed to do.
- How the agent performs its tasks.
- The overall purpose and functionality of the agent.
<img width="1236" height="524" alt="Screenshot 2026-12-20 at 9 44 07 am" src="https://github.com/user-attachments/assets/34f27553-ede0-4aa9-acd8-3fccba4b836c" />
---

## 2. Configuration

The **Configuration** section allows you to define how the agent behaves, which tools it can access, and how it interacts with users.

It includes the following components:

1. General
2. Instructions
3. Tools
4. Skills
5. MCP

### 2.1 General

The **General** section provides basic information about the agent.

| Field | Description |
|-------|-------------|
| Display Name | Defines the name displayed to users. |
| Description | Provides a short explanation of the agent's purpose and functionality. |
| Add Questions | Allows you to configure a list of suggested questions to help users start conversations with the agent. |
| Artifact Data | Enables or disables the use of artifact data to help the agent generate responses. |

<img width="940" height="790" alt="Screenshot 2026-12-20 at 9 44 31 am" src="https://github.com/user-attachments/assets/e31d18a9-3827-4f72-ba7a-c499876bed05" />

### 2.2 Instructions

The **Instructions** section defines how the agent reasons, executes tasks, and responds to users.

It includes the following configurations:

#### Model

Select the **Large Language Model (LLM)** that the agent will use to process requests and generate responses.

#### Orchestration Instructions

Orchestration instructions define how the agent:

- Reasons through tasks.
- Selects the appropriate tools.
- Sequences actions to complete tasks.
- Handles user requests.
- Makes decisions during execution.

**Example:**

```text
You are a helpful AI assistant designed to answer questions
about Artificial Intelligence, Machine Learning, and Data Science.

Your responsibilities:
1. Answer user questions clearly and accurately.
2. Explain technical concepts in simple language.
3. Provide practical examples whenever possible.
4. Break down complex topics into easy-to-understand steps.
5. If you do not know the answer, clearly say so.
6. Do not invent facts or information.

Response guidelines:
- Be friendly and professional.
- Keep answers concise but informative.
- Use bullet points when appropriate.
- Provide code examples when requested.
```

#### Response Instructions

Response instructions define how the agent should communicate with users.

These instructions control aspects such as:

- Response tone and style.
- Formatting preferences.
- Level of detail.
- Structure of generated responses.

#### Budget Configuration

Budget configuration allows you to control the execution limits of the agent.

| Configuration | Description |
|---------------|-------------|
| Time Limit | Defines the maximum execution time allowed for the agent. |
| Token Limit | Defines the maximum number of tokens the agent can consume during execution. |

These limits help prevent the agent from running indefinitely or consuming excessive resources.

Agent execution stops when a configured limit is reached.

<img width="652" height="781" alt="Screenshot 2026-12-20 at 9 45 16 am" src="https://github.com/user-attachments/assets/db845d18-a768-4995-8e33-af05504c48c3" />

---

### 2.3 Tools

The **Tools** section allows you to configure the tools that the agent can use during conversations.

Tools can be enabled or disabled depending on the agent's requirements.

#### Available Tools

| Tool | Description |
|------|-------------|
| Web Search | Allows the agent to search the web for up-to-date information. |
| Analytical Search | Enables more extensive analytics on search indexes. Additional costs may apply when using AI Functions. |
| Code Execution | Executes code in a secure sandbox to analyse data and solve problems. |
| Query Structured Data | Allows the agent to query structured data using semantic views. |
| Search Documents and Unstructured Data | Uses Cortex Search services to retrieve information from documents and other unstructured data. |
| Custom Tools | Allows developers to define custom functions that the agent can call. |

#### Code Execution: Artifact Repository

The Code Execution tool also supports an **Artifact Repository**.

This allows you to add Python libraries from an artifact repository for use during code execution.

#### Query Structured Data: Semantic Views

The **Query Structured Data** tool allows you to add semantic views that help the agent understand structured data.

Semantic views provide business context for the underlying data and support natural-language querying.

For example, users can ask questions in natural language, and the agent can generate SQL queries based on the configured semantic views.

#### Search Documents and Unstructured Data: Cortex Search

The **Cortex Search** integration allows the agent to retrieve relevant information from unstructured data sources.

This can be useful when building agents that answer questions based on documents and other indexed content.

#### Custom Tools

Custom tools allow you to extend the agent's capabilities by defining functions that the agent can invoke during execution.

<img width="1316" height="695" alt="Screenshot 2026-12-20 at 9 46 15 am" src="https://github.com/user-attachments/assets/0692d8b5-210e-48ed-ae09-45c90c0187c6" />

<img width="1312" height="358" alt="Screenshot 2026-12-20 at 9 46 30 am" src="https://github.com/user-attachments/assets/16363f87-0fb8-4dfe-ae67-5449f35a7f44" />

---

### 2.4 Skills

**Skills** allow users to run structured workflows through the agent.

They are useful for:

- Automating repetitive tasks.
- Defining reusable workflows.
- Standardising task execution.
- Reducing repeated manual instructions.

Skills can be added from:

- Database Catalog
- Git Repository

---

### 2.5 MCP (Model Context Protocol)

The **MCP** section allows you to connect MCP servers to enhance the agent's capabilities.

MCP servers can provide additional tools and integrations that the agent can use when processing requests.

---

## 3. Access

The **Access** section controls which users can access and interact with the agent.

Access is managed using roles.

### Key Capabilities

- Assign roles to the agent.
- Control which users can see the agent.
- Configure permissions for interacting with the agent.
- Manage access-level security.

This helps ensure that only authorised users can access and use the agent.

<img width="896" height="203" alt="Screenshot 2026-12-20 at 9 46 50 am" src="https://github.com/user-attachments/assets/d17fbb9a-a75a-401b-9812-38933b2dcf30" />

---

## 4. Evaluations

The **Evaluations** section helps assess the agent's performance, accuracy, and reliability.

It supports testing the agent against predefined datasets and analysing the results.

### Evaluation Workflow

| Feature | Description |
|---------|-------------|
| Evaluation Datasets | Prepare multiple test questions and expected outcomes. |
| Batch Evaluations | Run the agent against a predefined evaluation dataset. |
| Built-in Metrics | Score the agent using Snowflake's built-in evaluation metrics. |
| Custom Evaluations | Define custom LLM-based scoring criteria. |
| Evaluation Results | Inspect evaluation scores for individual test cases. |
| Traces | Investigate agent execution to understand failures and unexpected behaviour. |
| Version Comparisons | Compare evaluation results before and after modifying the agent's configuration. |

### Running Evaluations

Evaluations can be executed using:

1. **Snowflake Interface:** Configure and run evaluations through the Snowflake UI.
2. **Programmatic Execution:** Run evaluations using the `EXECUTE_AI_EVALUATION` functionality.

### Why Evaluations Are Important

Evaluations help developers:

- Measure agent response quality.
- Identify incorrect or unexpected responses.
- Investigate execution failures.
- Understand the impact of configuration changes.
- Compare agent performance across versions.
- Improve the reliability of the agent.

---

## 5. Observability

The **Observability** section provides visibility into how the agent processes requests and executes tasks.

It helps developers monitor agent behaviour, investigate failures, and understand execution performance.

### Observability Capabilities

| Feature | Description |
|---------|-------------|
| Conversation History | View user questions and agent responses across conversation threads. |
| Execution Traces | Inspect individual steps performed by the agent. |
| Tool Execution | Identify which tools were called, including their inputs and outputs. |
| LLM Planning | Inspect recorded planning and orchestration steps. |
| Latency | Investigate execution time and identify slow operations. |
| User Feedback | Review feedback associated with agent responses. |
| SQL Execution | Inspect SQL execution steps when applicable. |
| Errors and Spans | Investigate failed requests and problematic execution steps. |

### Why Observability Is Important

Observability helps developers:

- Understand how the agent processes user requests.
- Monitor tool usage.
- Identify performance bottlenecks.
- Investigate failed executions.
- Analyse LLM orchestration behaviour.
- Improve agent reliability and performance.

---

## 6. Preview

The **Preview** section allows you to test the agent while configuring or editing it.

It provides an interactive chat interface where you can submit questions and observe how the agent processes them.

### Key Capabilities

- Test the agent in edit mode.
- Submit questions through the chat interface.
- Observe how the agent processes each query.
- Inspect execution details.
- Analyse tool and resource usage.
- Investigate errors and failures.

### Inspect and Traces

During testing, you can use:

- **Show Inspect**
- **Show Traces**

These options provide detailed information about the agent's execution.

### Execution Details

The inspection interface provides visibility into:

| Component | Description |
|-----------|-------------|
| Session | Inspect information associated with the agent's execution session. |
| Events | View events generated during execution. |
| Tools | Inspect tools invoked by the agent. |
| Resources | Analyse resources used during execution. |
| Threads | Inspect conversation threads and their execution details. |
| Token Consumption | Review token usage associated with execution threads. |
| Errors and Failures | Identify errors or failures encountered during execution. |
| Tool and Resource Usage | Understand which tools and resources were used to process a request. |

### Why Preview Is Important

Preview helps developers validate agent behaviour before making it available to users.

It can be used to:

1. Test different user questions.
2. Validate agent responses.
3. Verify tool execution.
4. Inspect execution traces.
5. Monitor token consumption.
6. Identify configuration issues.
7. Investigate errors and failures.

<img width="1301" height="788" alt="Screenshot 2026-12-20 at 9 47 45 am" src="https://github.com/user-attachments/assets/588e1506-4a8e-462b-9f8e-96b10683febe" />


---

## Summary

The following table summarises the six main areas involved in creating and managing a Snowflake Cortex AI Agent.

| Area | Purpose |
|------|---------|
| **1. Overview** | Understand what the agent does and how it works. |
| **2. Configuration** | Configure the model, instructions, tools, skills, and MCP integrations. |
| **3. Access** | Manage role-based access and security. |
| **4. Evaluations** | Measure agent performance, accuracy, and reliability. |
| **5. Observability** | Monitor execution, tool usage, performance, and failures. |
| **6. Preview** | Test and debug the agent before making it available to users. |

---

## Conclusion

Snowflake Cortex AI provides capabilities for creating, configuring, evaluating, and monitoring AI agents.

Understanding these six areas helps developers:

- Configure agents according to their requirements.
- Extend agent capabilities using tools, skills, and MCP integrations.
- Control access through role-based permissions.
- Evaluate agent performance using built-in and custom metrics.
- Monitor agent behaviour through observability features.
- Test and debug agents using the Preview interface.
