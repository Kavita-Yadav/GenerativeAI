# LLM Model Settings/Config and Hyperparameters available in Bedrock:

1. System Prompt: Accept Text value
2. Model Reasoning: Enable or Disable with low/medium/High settings to control extended thinking of llm brain
3. Length: controls when and where the model stops generating text. It has two distinct control `Maximum output tokens` & `Stop sequences`. 
Maximum Output Tokens stops the modelbased on the volume(how much it was written). Stop Sequences stop the model based on content(what specific text it just wrote).
4. Randomness and diversity: It controls how determinstic and creative responses model can generate. It has 3 settings: Temperature, Top P & Top K.
5. Guardrails: To protect personal info or remove bad words, etc.
6. Prompt Caching: Reuse repetative test to save cost and enhance performance.

## Model Reasoning:
It is nothing but an extended thinking for llm models. It is inference mode where model allocates extra compute and generate 
an inernal chain of thought before producing its final answer. 
- *How it works:* Instead of immediately predicting the final output tokens, the model breaks down complex prompts, test hypotheses, catches its own mistakes and maps 
out logic in dedicated reasoning phase.
- *API & Billing:* when it is enabled via `ConverseAPI` or `InvokeMOdel` APIs (using `additionalModelRequestFields`), Bedrock return a seperate `reasoningContent` block
alongside the final text. These internal "thinking" tokens are billed as output tokens, and you can typically configure a token budget( or reasoning effort level) to 
balance latency, cost and accuracy. Settings like: `Low/Small Budget(eg: 1024 tokens)` then Latency will be `Fast(seconds) and Cost will be `Low` however if we set it 
`High/Large Budget` then Latency will be `Slow(tens of seconds to minutes)` and Cost will be `High (all thinking tokens billed as output)`.
- *How to use Token Budget (budget_tokens):* A token budget sets a strict numerical ceiling on how many internal thinking tokens the model can generate for a single request. 
Models like Anthropic Claude (e.g., Claude 3.7 Sonnet / Claude 4) use this approach. You pass an explicit integer (for example, `budget_tokens: 4000`) in your API call, 
which must be smaller than your overall `max_tokens` limit. In this case, modle behaviour will be If a question is simple, it might only use 200 tokens and stop early; 
if it's a complex coding or math problem, it can use the full 4,000 tokens before writing the final response.
- How to use Reasoning Effort Level(`reasoning_effort): Instead of picking an extra token count, some models (such as OpenAI o-series models or Amazon Nova reasoning 
configurations) abstract this into qualitative presets like `low`, `medium` or `high`.
  * `Low`: Minimal internal scratchpad. Fastest response and lowest cost; best for straightforward tasks that still benefit from a quick sanity check.
  * `Medium`: Balanced reasoning depth. Good default for general problem-solving, multi-step summaries, or moderate code generation.
  * `Hig`h: Maximum compute and deep step-by-step verification. Slowest and most expensive, reserved for complex debugging, proofs, or architectural design.

## Length: 
It basically helps to control when and where the model stops generating text. It can be use via `inferenceConfig` paramter in the API. It has two distinct controls:
Maximum Output tokens( `maxTokens`) and Stop sequences (`stopSequences`).
- *How it maximum output tokens work:* A token is roughly ¾ of a word (or about 4 characters in English). If you set maxTokens to 500, the model will stop generating 
immediately once it hits 500 tokens—even if it is mid-sentence or mid-code block.
- *Why use it:* To control API costs, prevent runaway generation loops, and ensure responses fit within your application's UI or latency limits.
- *How Stop Sequences work:* A stop sequence is a specific character, word, or string that acts as a "tripwire." The moment the model generates that exact string, 
it immediately halts generation. Example: You pass a list of strings (for example, ["\n\nHuman:", "---", "END"]). As the model predicts tokens one by one, if the 
output matches one of your stop sequences, Bedrock cuts off the stream and returns stopReason: "stop_sequence". Note that the stop sequence itself is usually excluded 
from the final returned text.
- *Why use it*:
  * `Multi-turn chat formatting:` Prevent the model from hallucinating the next turn of a conversation (e.g., stopping at User: so it doesn't write both sides of a dialogue).
  * `Structured extraction / Few-shot prompting:` If you show the model examples separated by ###, adding ### as a stop sequence ensures it stops right after answering your 
    prompt instead of inventing new examples.
  * `Strict formatting:` Stop immediately after a closing XML tag (like </answer>) or a newline (\n) when you only want a single line of output.

## Randomness and diversity:
These settings control how predictable or creative the model's word choices are. When an LLM generates text, it doesn't just pick one word—it calculates a probability 
score for every possible next token in its vocabulary (e.g., after "The sky is...", "blue" might have an 80% probability, "clear" 10%, "gray" 5%, and "green" 0.01%). 
Temperature, Top P, and Top K are mathematical filters that govern how the model picks from that ranked list.
- *Temperature(Confidence/Sharpness):* It ranges between 0.0 to 1.0 which scales probability distribution before a token is chosen, controlling how willing the model is 
  to take risks on lower-probability words.
  * Low Temperature (0.0 to 0.3): Sharpens the probability so the highest-ranked token almost always wins. At 0.0, the model becomes nearly deterministic - asking the 
  same question twice yields the exact same factual, predictable answer.
  * High Temperature( 0.7 -1.0): Flattens the probabilities, giving less likely words a much higher chance if being picked. This produce more varied, creative or 
  unexpected phrasing, though setting it too high risks incoherent or hallucinated output.
- *Top K(Fixed Cutoff Count):* It trims the candidate pool by keeping only the top K most probable tokens and discarding everything else.
  * How it works: If `Top K = 5`, the model looks at the 5 highest-scoring next words and ignores the other 50k+ words in its vocabulary, regardless of their probability scores.
- *Top P/Nucleus Sampling(Dynamic Probability Cutoff):* Top P ( a decimal from 0.0 to 1.0) trims the candiate pool dynamically by adding up the probabilities of the top tokens 
  from highest to lowest until their cumulative sum reaches P.
  * How it works: Suppose you set Top P = 0.9 (90%). High-certainty prompt: If `blue` has an 85% probability and `clear` has 10%, their sum hits 95%(passing 0.9), so the pool 
    stops at just those 2 words.
  * Open-ended prompt: if you ask "Write a story about a...", the top 30 nouns might each have a 3% probability, so the pool dynamically expands to include all 30 worsd to 
    reach 90%. It is generally preferred over the Top K as it automatically adapts the vocabulary size to how confident the model is at each step.
- *Best practices to use them together:* When multiple settings are active, the model typically applies Top K and Top P first to filter out unlikely/nonsensical tokens, 
  and then uses Temperature to sample from the remaining candidates. AWS and model providers (like Anthropic and Amazon) generally recommend adjusting either 
  Temperature or Top P, while leaving the other at its default (1.0). Tuning both aggressively at the same time makes model behavior harder to predict.

## Guardrails:
These are used for protecting personal info or naughty/bad words to be used. When guardrails is triggered it either blocks the request/responses with custom fallback message or mask sensitive text.
The 6 Configurable Safeguards:
- **Content Filters:** Detects and blocks harmful text and images across categories including Hate, Insults, Sexual content, Violence, Misconduct, 
and Prompt Attacks (such as jailbreaks and prompt injections). You can set filter thresholds (`None`, `Low`, `Medium`, `High`) independently for inputs and outputs.
- **Denied Topics:** Lets you define off-limits subjects in plain natural language (e.g., "Do not provide personalized investment or medical advice"). 
Guardrails evaluates user intent rather than relying strictly on keyword matching.
- **Word Filters:** Blocks exact-match words, phrases, or profanity—commonly used to filter out competitor names or restricted internal terminology.
- **Sensitive Info Filters (PII):** Detects Personally Identifiable Information (such as SSNs, credit card numbers, emails, phone numbers, or AWS keys) 
as well as custom Regex patterns (e.g., internal employee IDs). You can configure it to either block the message entirely or mask/anonymize the data (e.g., replacing an email with {EMAIL})
- **Contextual Grounding Checks:** Designed primarily for Retrieval-Augmented Generation (RAG) workflows. It scores the model's response on two metrics—Grounding 
(is the answer factually supported by your retrieved source documents?) and Relevance (does it actually answer the user's question?)—and blocks hallucinated or off-topic responses
- **Automated Reasoning Checks:** Uses formal mathematical logic to verify that an LLM's response strictly complies with uploaded policy documents or business 
rules, flagging logical contradictions or missing assumptions.
- *How to apply guardrails:*
  * Inline with Bedrock Models: Pass the `guardrailIndentifier` and `Converse` or `InvokeModel` API calls or attach it Bedrock Agent/Knowledge Base.
  * Standalone (`ApplyGuardrail` API): It can call the guardrail independently to evaluate text w/o invoking a Bedrock LLM.

## Prompt Caching:
It is a performance and cost-optimization feature that lets you store and reuse frequently repeated parts of your prompt—such as large system instructions, 
massive reference documents, codebases, or multi-turn conversation history—across multiple API calls. Instead of paying full price and waiting for the model 
to re-process the exact same 50,000-token manual on every single user message, Bedrock caches the processed state (the key-value attention states) in memory 
so subsequent requests can skip straight to the new question.
- *How Prompt Caching Works:* Prompt caching relies on exact prefix matching. The model reads your prompt from top to bottom (system → tools → messages). 
  * Place static content first: Everything you want to cache (system prompt, tool definitions, large documents, few-shot examples) must sit at the very beginning of the request.
  * Add a checkpoint (cachePoint): You insert a cache checkpoint right after the static block.
  * Place dynamic content last: The user's specific question or latest chat turn goes after the checkpoint.
*Important Constraint:* Models require a minimum token threshold per cached block (commonly 1,024 tokens or 2,048 tokens, depending on the model like Claude or Amazon Nova). 
If your prefix is shorter than the minimum, Bedrock simply ignores the checkpoint and processes it normally.
- *How to Use It (Amazon Bedrock Converse API):* You enable prompt caching by inserting {"cachePoint": {"type": "default"}} inside your system, messages, or toolConfig arrays.
- *Best Practices for Maximum Cache Hits:*
  * Never put timestamps or dynamic user IDs at the top: Putting "Current time: 16:52:01" inside your system prompt changes the prefix on every call, breaking the cache every 
    single time. Put dynamic metadata in the final user message instead.
  * Use multiple checkpoints for multi-turn chat: You can place up to 4 checkpoints per request—for example, one after your tool definitions, one after your system prompt, 
    and one at the end of the previous conversation turn so the growing chat history stays cached as the user keeps talking.

## Compare Mode:
We have compare mode to check the performance of two models side by side by using same prompt, how is the results quality between two models. But make sure we are using right
configs between them those are comparable.

## Here's the current structure of Converse:
```
POST /model/modelId/converse HTTP/1.1
Content-type: application/json
 
{
   "additionalModelRequestFields": JSON value,
   "additionalModelResponseFieldPaths": [ "string" ],
   "guardrailConfig": { 
      "guardrailIdentifier": "string",
      "guardrailVersion": "string",
      "trace": "string"
   },
   "inferenceConfig": { 
      "maxTokens": number,
      "stopSequences": [ "string" ],
      "temperature": number,
      "topP": number
   },
   "messages": [ 
      { 
         "content": [ 
            { ... }
         ],
         "role": "string"
      }
   ],
   "outputConfig": { 
      "textFormat": { 
         "structure": { ... },
         "type": "string"
      }
   },
   "performanceConfig": { 
      "latency": "string"
   },
   "promptVariables": { 
      "string" : { ... }
   },
   "requestMetadata": { 
      "string" : "string" 
   },
   "serviceTier": { 
      "type": "string"
   },
   "system": [ 
      { ... }
   ],
   "toolConfig": { 
      "toolChoice": { ... },
      "tools": [ 
         { ... }
      ]
   }
}
```








