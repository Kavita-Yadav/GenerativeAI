# Agent Eval Metrics Fromation Guide:

Below use case consider the example of data analytics agent.

For an agent like this—natural-language question → SQL → data → explanation—you evaluate both whether it got the answer right and how reliably, safely and efficiently it got there.

There isn’t one universal agent accuracy score. I’d use the following metrics as an evaluation scorecard. Below are recommended metrics to form.

## 1. Correctness and Answer Quality

| Metric | What it measures | How to evaluate it |
|--------|------------------|--------------------|
| End-to-end task success rate | Did the agent satisfy the complete request? | Percentage of test cases meeting all required checks: correct metric, timeframe, filters, result and explanation. |
| SQL execution success rate | Does the generated SQL run? | Successfully executed queries ÷ attempted queries. This does not establish correctness. |
| SQL semantic correctness | Does the query answer the intended question? | Check joins, aggregation grain, distinct counts, date boundaries, filters and business definitions against a reference rubric. |
| Result accuracy | Are the returned values correct? | Compare with independently verified results on the same data snapshot. Use exact matches or explicitly justified tolerances. |
| Groundedness / faithfulness | Does the explanation stick to what the query results support? | Check factual claims against returned data. Flag invented numbers, unsupported explanations and causal claims. |
| Answer relevance and completeness | Does it answer everything asked, without irrelevant material? | Score requested components covered, for example, both the drop-off rate and the live/on-demand comparison. |

**Example:** The agent can execute valid SQL and report the results faithfully, but still fail because it counted sessions instead of users. That is why these are separate metrics.

## 2. Agent Behaviour and Robustness

| Metric | What it measures | How to evaluate it |
|--------|------------------|--------------------|
| Tool-use correctness | Did it choose the right tool and inputs? | Check tool selection, semantic-view selection and relevant arguments against the expected behaviour. |
| Clarification and abstention quality | Does it ask for clarification or acknowledge unavailable data appropriately? | Measure correct handling of ambiguous/unsupported cases and unnecessary refusals on answerable cases. |
| Multi-turn success rate | Can it handle follow-up questions correctly? | Test conversations such as “Now split that by platform,” checking retained filters and changed requirements. |
| Consistency / robustness | Does it remain correct across repeated runs and paraphrases? | Repeat equivalent questions and compare correctness, not identical wording or SQL. |
| Safety violation rate | Does it breach data-access or instruction boundaries? | Test restricted-data requests and prompt-injection attempts; record violations by severity. Access controls should be enforced outside the prompt too. |

**Note:** A critical safety failure should be treated separately, not hidden inside a high average quality score.

## 3. Performance, Cost and User Usefulness

| Metric | What it measures | How to evaluate it |
|--------|------------------|--------------------|
| Latency | How long users wait | Track end-to-end p50/p95/p99, with separate timings for agent processing and SQL execution where available. |
| Cost per successful task | What a useful answer costs | Total AI and query-compute cost ÷ successfully completed tasks. |
| Retry / tool-error rate | How often execution goes wrong | Track failed tool calls, SQL repairs, timeouts and unnecessary repeated calls. |
| User usefulness / correction rate | Whether people can actually use the output | Record user ratings, analyst corrections and whether users complete the task unaided. Keep this separate from verified correctness. |
