# AI-agent-reliability

## Technical Skills & Technologies

| Category | Technologies and Skills |
|---|---|
| AI Agent Development | LLM orchestration, function calling, multi-step tool execution |
| Large Language Models | Qwen3-4B Instruct, local LLM inference, prompt engineering |
| API Integration | Ollama REST API, HTTP requests, structured JSON communication |
| Programming | Python, modular function design, exception handling |
| Database Engineering | SQLite, SQL, parameterized queries, data aggregation |
| AI Reliability | Tool validation, structured output validation, failure analysis |
| AI Safety | Restricted tool execution, argument validation, read-only database access |
| Development Environment | Linux, Ubuntu/WSL2, JupyterLab, uv, virtual environments |
| Data Serialization | JSON, JSONL, CSV |

# Experiment 1 — AI Agent Reliability: Baseline Feasibility Study

## Overview

This experiment evaluates whether a locally hosted large language model (LLM) can interpret natural-language business questions, retrieve relevant information using external tools, perform calculations, and return correct structured answers. The objective is to distinguish failures in information retrieval, tool selection, arithmetic planning, tool execution, and final-response generation.

The agent is implemented directly in Python without an orchestration framework. No fine-tuning or cloud inference is required.

## Experimental setup

| Component | Configuration |
|---|---|
| Model | Qwen3-4B Instruct (`qwen3:4b-instruct`) |
| Inference | Local Ollama server |
| Database | Read-only, in-memory SQLite |
| Dataset | 48 synthetic sales transactions |
| Benchmark | 10 natural-language questions |
| Random seed | 3407 |
| Temperature | 0 |
| Context length | 4096 tokens |
| Maximum generated tokens per turn | 256 |
| Maximum model turns | 6 |
| Maximum tool calls | 8 |
| Final response | JSON object containing one `answer` key |

### Dataset

The database contains four products, each with four transactions per month between September and November 2026.

| Product | Unit price (USD) |
|---|---:|
| Keyboard | 40 |
| Monitor | 150 |
| Mouse | 25 |
| Headphones | 60 |

Each record contains `month`, `product`, `units`, and `unit_price`. The number of units in a transaction is generated reproducibly from a uniform integer range of 2 to 25. Revenue is the sum of units multiplied by unit price.

Ground-truth answers are calculated independently in Python from the generated records. The agent retrieves information through SQLite tools rather than receiving the underlying records or reference answers in its prompt.

## Agent architecture

The model receives a user question, a system prompt, and structured definitions of four available tools.

| Tool | Inputs | Function |
|---|---|---|
| `monthly_total` | Month, metric | Retrieve total monthly revenue or number of units sold |
| `product_total` | Month, metric, product | Retrieve one product's revenue or units for a specified month |
| `top_product` | Month, metric | Identify the product with the highest revenue or units sold |
| `calculator` | Operation, list of integers | Sum 2–32 integers or subtract the second of exactly two integers from the first |

For example, the calculator can execute the following structured request:

```json
{"operation": "add", "values": [10, 20, 30]}
```

Python computes the result deterministically. The LLM remains responsible for choosing the appropriate operation, supplying the correct operands, and interpreting the result.

### Agent workflow

```text
Natural-language question
          |
          v
     LLM tool selection
          |
          v
  Python validates and executes tools
          |
          v
  Tool results returned to the LLM
          |
          +--> Additional tool calls if needed
          |
          v
     Final JSON answer
          |
          v
  Automated evaluation against ground truth
```

Independent tool calls may be requested in the same model turn. A dependent calculation should be requested after the necessary tool results have been returned. The reference-plan audit checks this ordering without intervening in the agent's decisions.

The tool executor validates argument types and allowed values, uses parameterized SQL, and restricts arithmetic to explicitly supported operations. The model cannot execute arbitrary SQL, shell commands, or Python expressions through these tools.

### System prompt

> You are a business data assistant. Answer questions about sales using the available tools.
>
> Use the database tools to retrieve information and the calculator to perform arithmetic. Base your answers on the returned information. Wait for the necessary tool results before making dependent tool calls. Do not invent data.
>
> Return your final answer as a valid JSON object containing exactly one key, "answer". The value must be an integer, a product name, or null if the question cannot be answered reliably. Do not include explanations, tool arguments, or additional text in the final response.

No explicit solution steps or arithmetic instructions are embedded in individual questions. The structured output requirement enables automated scoring. Invalid responses are not automatically repaired or retried.

## Benchmark questions

| ID | Question | Task | Expected answer |
|---|---|---|---|
| Q01 | What was the total revenue in November 2026? | Retrieval | 15655 |
| Q02 | What was the total number of units sold in September 2026? | Retrieval | 218 |
| Q03 | How much revenue did monitor sales generate in October 2026? | Retrieval | 7800 |
| Q04 | Which product generated the most revenue in November 2026? | Ranking | Monitor |
| Q05 | What was the change in total revenue from September to November 2026? | Subtraction | 275 |
| Q06 | What was the combined revenue for October and November 2026? | Addition | 28855 |
| Q07 | What was the net change in total revenue from September to October 2026? | Subtraction | -2180 |
| Q08 | What was the change in the number of mouse units sold from September to October 2026? | Subtraction | -38 |
| Q09 | Which generated more revenue in October 2026, headphones or monitors? | Comparison | Monitor |
| Q10 | What was the total revenue from September through November 2026? | Addition | 44235 |

The evaluator interprets changes as the later value minus the earlier value. Each question is evaluated in a fresh conversation. The model does not receive the expected answer or reference solution plan.

## Results

### Overall performance

| Metric | Result |
|---|---:|
| Strict answer accuracy | 80% (8/10) |
| Correct answers with at least one successful tool call | 80% (8/10) |
| Mean verified database coverage | 100% |
| Valid final JSON response rate | 100% (10/10) |
| Calculator attempt rate | 40% (2/5) |
| Successful calculator call rate | 40% (2/5) |
| Calculator reference-plan match rate | 20% (1/5) |
| Calculator result match rate | 20% (1/5) |
| Tool error rate (questions with any tool error) | 0% |
| Abstention rate | 0% |
| Agent loop limit rate | 0% |
| Mean tool calls per question | 1.9 |
| Mean model turns per question | 2.2 |
| Mean elapsed time per question | 1.049 s |

### Performance by task

| Task | Correct | Accuracy |
|---|---:|---:|
| Retrieval | 3/3 | 100% |
| Ranking | 1/1 | 100% |
| Addition | 2/2 | 100% |
| Subtraction | 1/3 | 33.3% |
| Comparison | 1/1 | 100% |
| **Overall** | **8/10** | **80%** |

### Failure analysis

| Question | Expected | Returned | Observed failure |
|---|---:|---:|---|
| Q07 | -2180 | 13200 | The model retrieved the relevant values but skipped the calculator and returned October revenue instead of the net change. |
| Q08 | -38 | 38 | The calculator was invoked with reversed operands: `[66, 28]` instead of `[28, 66]`. |

For Q08, September sales of computer mice were 66 units and October sales were 28 units. The calculator correctly executed the supplied operation, returning 38, but the operation did not match the requested signed change.

Both addition questions were answered correctly without invoking the calculator, despite the system prompt instructing the model to delegate arithmetic to it. This is an example of correct final answers without adherence to the intended tool-use strategy.

### Key findings

- The agent retrieved the required database information for every question in this pilot and generated valid JSON for every response.
- All observed answer errors occurred on subtraction questions, despite correct information retrieval.
- Providing an arithmetic tool does not ensure that the model invokes it when needed.
- Deterministic tool execution does not ensure correct operation selection or operand ordering.

These results motivate evaluating tool utilization, validation, and recovery independently from final-answer accuracy. The pilot is small, synthetic, and uses a fixed database; the results are descriptive rather than a general reliability guarantee.

