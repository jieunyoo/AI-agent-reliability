# AI-agent-reliability

## Project Overview

This project explores how to build a reliable AI agent from the ground up using a locally hosted large language model. I developed a Python-based agent that interprets natural-language business questions, interacts with a SQLite database, selects computational tools, and generates structured answers. Rather than relying on a prebuilt agent framework, I implemented the underlying workflow myself, developing practical skills in LLM orchestration, function calling, REST API integration, SQL, input validation, and automated evaluation.

After identifying systematic weaknesses in the agent’s arithmetic reasoning, I designed and evaluated targeted improvements through prompt engineering and tool design. These improvements increased answer accuracy from 86% to 99%, with 100% accuracy on a small independent validation dataset, without modifying the model’s weights. The project combines AI development, software engineering, and experimental research, demonstrating how systematic failure analysis and controlled experimentation can improve AI system reliability. The entire system runs locally without dependence on paid inference APIs or cloud infrastructure.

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

This experiment evaluates whether a locally hosted large language model (LLM) can interpret natural-language business questions, retrieve information using external tools, perform calculations, and return correct answers. The objective is to understand how reliably an AI agent makes decisions and identify where failures occur.

The agent is implemented directly in Python, with custom logic for managing LLM interactions, tool execution, and multi-step decision-making, rather than relying on a prebuilt agent framework.

The responsibilities are divided between the LLM and the Python application as follows:

The LLM is responsible for:
- Understanding the user's question.
- Selecting the appropriate tools and generating their inputs.
- Determining whether additional information or calculations are needed.
- Interpreting tool results and generating the final answer.
  
The Python application is responsible for:
- Providing the available tools to the LLM.
- Validating and executing requested functions.
- Retrieving information through SQL queries against a SQLite database.
- Performing calculations using a deterministic calculator.
- Returning tool results to the LLM and managing the overall workflow.
  
This architecture allows the LLM to make independent decisions while maintaining programmatic control over execution. Final answers are evaluated against independently calculated ground-truth values, and all tool interactions are recorded for performance evaluation and failure analysis.

The entire system is developed and executed locally using open-source tools and a locally hosted LLM, demonstrating a cost-efficient approach to AI agent development without reliance on cloud infrastructure or paid inference APIs.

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

The LLM can request multiple pieces of information at once. If a calculation requires information from the database, the LLM must first receive the relevant data. The python code records these interactions and checks afterward whether the LLM performed the steps in the correct order, without correcting its decisions during execution.

For security and reliability, the Python application checks the LLM’s requests before executing them. Database access is restricted to predefined SQL queries, and the calculator supports only approved arithmetic operations. This prevents the LLM from executing arbitrary SQL commands, system commands, or Python code through the available tools.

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

Each question is evaluated in a fresh conversation. The model does not receive the expected answer or reference solution plan.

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

# Experiment 1 Extended (100 Questions)

## Objective

Evaluate the reliability of a locally hosted AI agent across 100 natural-language business questions, focusing on information retrieval, tool selection, arithmetic reasoning, and final-answer accuracy.

The agent uses a custom Python workflow, Qwen3-4B Instruct through Ollama, a read-only SQLite database, and a deterministic calculator. The system runs locally on consumer hardware without paid inference APIs or cloud infrastructure.

## Experimental setup

The benchmark uses 48 synthetic sales transactions covering four products and three months. The LLM selects predefined tools and generates their inputs, while Python validates and executes the requested functions. Final answers are compared against independently calculated ground truth.

| Parameter | Configuration |
|---|---|
| Model | Qwen3-4B Instruct |
| Available tools | Three database tools and one calculator |
| Questions | 100 |
| Revenue / units questions | 50 / 50 |
| Positive / negative subtraction answers | 12 / 12 |
| Temperature | 0 |
| Random seed | 3407 |

## Results

| Task | Correct | Accuracy |
|---|---:|---:|
| Monthly retrieval | 6/6 | 100% |
| Product retrieval | 24/24 | 100% |
| Ranking | 6/6 | 100% |
| Addition | 20/20 | 100% |
| Comparison | 20/20 | 100% |
| Subtraction | 10/24 | 41.7% |
| **Overall** | **86/100** | **86%** |

## Failure analysis

All 14 incorrect answers occurred in subtraction tasks.

| Failure type | Count |
|---|---:|
| Incorrect sign | 8 |
| Returned the final month's value instead of the change | 2 |
| Incorrect arithmetic operation | 2 |
| Other incorrect arithmetic result | 2 |

The model answered 10 of 12 positive-difference questions correctly (83.3%), but none of the 12 negative-difference questions correctly (0%).

For example, when calculating the change in mouse sales from September (66 units) to October (28 units), the LLM invoked the calculator with operands `[66, 28]`, returning 38 instead of -38. The calculator worked correctly; the model selected the wrong operand order.

## Key findings

- The agent retrieved all required database information and generated valid JSON for every question.
- Providing a calculator did not guarantee that the agent used it; 33 of 44 arithmetic questions were answered without invoking it.
- Correct tool execution did not guarantee correct arithmetic planning or final answers.
- Some questions prompted unnecessary retrieval of intermediate months, highlighting a potential limitation in interpreting time intervals.

# Experiment 2 — Improving AI Agent Reliability Through Tool Design

## Motivation

Experiment 1 established that the AI agent could retrieve information from a database reliably but struggled with arithmetic reasoning, particularly when calculating decreases. Expanding the benchmark to 100 questions revealed that providing a calculator alone did not guarantee correct tool selection or arithmetic execution.

This experiment addresses those limitations through prompt engineering and improved tool design rather than model fine-tuning.

## Approach

Three configurations were compared using the same underlying LLM, database, and benchmark:

- **Baseline:** The original agent with its existing database and calculator tools.
- **Prompt engineering:** Clarified how increases and decreases should be reported.
- **Tool design:** Introduced a specialized `net_change` function that combines database retrieval and arithmetic in a single tool.

The LLM independently decides which tools to use, while Python validates requests and performs the calculations. The new tool reduces the opportunity for incorrect subtraction order and unnecessary data retrieval.

## Results

| Configuration | Answer accuracy |
|---|---:|
| Original agent | 86% |
| Improved prompt | 93% |
| Improved tool design | **99%** |

The improved tool design resolved every original subtraction error and reduced execution time. To test whether these improvements extended to unfamiliar data, the original and improved agents were also evaluated on 20 unseen questions using a new synthetic dataset. Accuracy increased from **65% to 100%** on this independent validation set.

One new error remained in the original benchmark: the agent retrieved the correct information but bypassed the calculator and produced an incorrect sum. This illustrates why consistent tool utilization remains important.

## Project conclusion

The project progressed from building a functional AI agent to identifying its weaknesses through quantitative evaluation, developing targeted solutions, and validating those improvements on unseen questions.

The results demonstrate that improved tool design and deterministic computation can substantially enhance AI agent reliability without retraining the model. Although the synthetic benchmark is limited in scope, the study provides a practical example of how controlled experimentation and software engineering can improve AI systems.

