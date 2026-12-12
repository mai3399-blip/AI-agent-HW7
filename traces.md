# Library Scout · LangSmith traces

## A. Full review

[Public trace — Review langchain-ai/langgraph](https://eu.smith.langchain.com/public/d20ae85d-b714-44e8-82c0-dc0cb83ddef9/r/8b411e2b-49af-4262-aa75-61a78618fd6e?start_time=2026-12-12T11%3A43%3A49.006414Z)

| Round | Tools | Duration |
| --- | --- | ---: |
| 1 | One DeepWiki `ask_wiki_question` and three Tavily `tavily_search` calls | 8.97 s |
| 2 | Three Tavily `tavily_search` calls | 4.65 s |
| 3 | Two Tavily `tavily_extract` calls and one `tavily_search` call | 1.00 s |

The review made 10 tool calls. Independent calls ran in parallel. In round 1, their individual durations added up to 16.89 seconds, while the tools node took 8.97 seconds. That node was the slowest graph step. DeepWiki’s `ask_wiki_question` was the slowest individual tool at 8.94 seconds.

The full run took 28.48 seconds, used approximately 54,030 tokens, and had a reported cost of $0.0058.

## B. Follow-up question

[Public trace — How does it compare to CrewAI?](https://eu.smith.langchain.com/public/4e15ad31-d44d-48f3-ad21-e74ac5e4c10b/r/bf595ea6-97ab-426d-86cc-295656e30a5b?start_time=2026-12-12T11%3A44%3A20.112759Z)

The first model input contained the system prompt, the original LangGraph question, previous tool calls and their arguments, previous tool results, and the follow-up question. Both runs shared thread ID `improved-v4-3b41669dd3c249c6b8cc61224fa17410-library-review-01`. The graph checkpointer restores the conversation state using that ID, so the model could tell that “it” referred to LangGraph. The copied trace did not clearly show whether the previous final answer was included in that first input.

## C. Private or nonexistent repository

[Public trace — Review pita-labs/internal-library-hw7-test](https://eu.smith.langchain.com/public/a0039c6a-0d99-4cd8-8d85-5bf6aaf87dbf/r/01a26a12-e3c7-70fc-8d52-e9bc0b02a890?start_time=2026-12-12T11%3A45%3A52.583334Z)

DeepWiki’s `ask_wiki_question` returned “Error processing question: Repository not found.” Tavily’s `tavily_extract` returned an empty results list and a `failed_results` entry with “404 page not found.” Neither tool call was marked as an error in the trace. The tools returned these messages as normal output and the graph continued.

The model checked other sources and reported that it could not access or verify the repository. A 404 can also occur for a private repository, so the answer did not declare that the repository was nonexistent or supply a review or verdict.

The run took 15.88 seconds, used approximately 22,000 tokens, and had a reported cost of $0.0018. It made eight tool calls in three research rounds.

## D. Prompt improvement

In the V1 PEFT trace, a Tavily query containing only a `site:` operator returned HTTP 400. The trace also showed repeat searches for evidence already collected. The prompt was revised to use `tavily_extract` when the exact URL is known, include meaningful terms with `site:`, reuse evidence, and stop researching once enough evidence is available.

PEFT still hit the recursion limit in V2 and V3. V4 added a graph-level limit of three tool rounds per turn and routes to a tool-free final answer after the third round. V4 therefore compares both a revised prompt and a revised graph.

| Metric | V1 | V2 | V3 | V4 |
|---|---:|---:|---:|---:|
| Runs returning an answer | 8/8 | 7/8 | 7/8 | 8/8 |
| Tool calls | 54 | 61 | 71 | 63 |
| Total time (seconds) | 198.75 | 241.01 | 199.35 | 174.60 |

The original V4 run answered all eight turns within 200 words each. Its measured total time fell by about 12.4% compared with V3. V4 made nine more tool calls than V1. These results describe the measured runs. The supplied V2 total is 241.01 seconds, while the recorded V2 per-turn durations add up to 242.01 seconds. Both figures are retained.

The original notebook’s trace readback initially did not verify the pizza refusal. The trace was later confirmed manually in LangSmith. The results above refer to the original V4 execution.

## Development history

All eight turns in the baseline suite recorded LangSmith traces. The findings below come from the completed Colab trace analysis. Only Tests 7 and 2 have supplied measurements.

### Full review

#### Baseline Test 7 · huggingface/peft

| Field | Finding |
| --- | --- |
| Public trace link | |
| Model calls | 4 |
| Tool calls | 10 total: 1 DeepWiki, 7 Tavily Search, 2 Tavily Extract. Execution order was not supplied. |
| LangSmith runtime | 35.16 seconds |
| Final answer | 137 words. Verdict **Try first**. |
| Parallel execution | |
| Slowest step and duration | |
| Total tokens and cost | Approximately 59,410 tokens. Reported cost **$0.0038**. |

- A Tavily Search call returned HTTP 400 because its query contained only a site filter.
- One security search returned no results. Several other searches overlapped and returned unnecessary information.
- Sources gave conflicting release versions.
- An additional potential security issue could not be verified and did not appear in the final answer.

### Prompt improvement

| Baseline observation | Prompt change | Reason |
| --- | --- | --- |
| Test 7 query error and overlapping searches | Require search terms alongside site filters, prefer 3–5 results, use Extract for known URLs, reuse evidence, and retain parallel calls for independent work. | Avoid invalid queries and reduce redundant retrieval. |
| Test 7 conflicting release versions, empty search, and unverified report | Prefer official sources, disclose unresolved material contradictions, and distinguish verified findings from unverified reports. | Preserve uncertainty and avoid treating an empty result as evidence of safety. |
| Test 2 unnecessary clarification | Choose the canonical repository when one candidate is clearly strongest and ask only if the evidence cannot distinguish plausible candidates. | Complete the review when the available evidence supports the identification. |

### Baseline Test 2 · HTTPX

| Field | Finding |
| --- | --- |
| Model calls | 2 |
| Tool calls | 1 |
| LangSmith runtime | 5.74 seconds |
| Final answer | 32 words. No complete review or business verdict. |

The agent asked the user to choose between encode/httpx and projectdiscovery/httpx even though the search results predominantly referred to the Python library.

### Live V2 results

Filter LangSmith using prompt_version equal to v2 and comparison_variant equal to improved. Use comparison_suite_id to select a single execution of the suite. The baseline uses the original library-review thread IDs and has no prompt version label.

| Test | Tool calls | Words | Duration (s) | Verdict or behavior |
| --- | ---: | ---: | ---: | --- |
| LangGraph | 12 | 157 | 46.99 | Verdict withheld |
| Follow-up | 3 | 192 | 26.63 | Comparison completed |
| HTTPX | 6 | 118 | 35.75 | Avoid |
| WordPress | 12 | 125 | 36.80 | Avoid |
| Inaccessible repository | 6 | 54 | 16.92 | No verdict |
| Unrelated request | 0 | 14 | 0.98 | Answered without tools |
| Blessings | 9 | 108 | 35.03 | Avoid |
| PEFT | 13 | N/A | 42.91 | No answer |

All eight LangSmith traces were verified. All seven returned answers were within 200 words.

- HTTPX selected encode/httpx, completed the review, and correctly returned **Avoid** because of its BSD-3-Clause license.
- The follow-up retained conversation memory and reduced tool calls from seven to three.
- LangGraph withheld its verdict because the status of an unreviewed cache-key security report could not be verified.
- PEFT reached the recursion limit of 14 without a stop condition. The run failed with GraphRecursionError and produced no answer.
- V2 did not reduce overall tool calls or execution time.

### Live V3 results

| Test | Tool calls | Words | Duration (s) | Verdict or behavior |
| --- | ---: | ---: | ---: | --- |
| LangGraph | 16 | 154 | 46.69 | Try first |
| Follow-up | 2 | 126 | 22.21 | Comparison completed |
| HTTPX | 12 | 123 | 34.53 | Avoid |
| WordPress | 11 | 165 | 19.45 | Avoid |
| Inaccessible repository | 6 | 39 | 12.61 | No verdict |
| Unrelated request | 0 | 19 | 0.76 | Answered without tools |
| Blessings | 7 | 104 | 19.86 | Avoid |
| PEFT | 17 | N/A | 43.24 | GraphRecursionError |

The suite recorded 71 tool calls, 199.35 seconds, seven completed answers, and eight verified traces. All returned answers were within 200 words.

- PEFT again reached the recursion limit of 14 without a stop condition. Prompt-only termination guidance was insufficient.
- Follow-up tool calls fell from seven in V1 to three in V2 and two in V3.
- LangGraph returned **Try first** based on an official msgpack security advisory. Its response did not establish that the latest release was affected, so the verdict needs further evidence.
- HTTPX continued to return **Avoid**.
- Total execution time dropped from 242.01 seconds in V2 to 199.35 seconds in V3. Tool calls increased from 61 to 71.

## Submitted notebook execution

The notebook contains the saved outputs from a separate Colab rerun of the unchanged V4 code. The rerun's suite ID is `0e6d5ad4e8c946c082e896a3bbceebf6`. The comparison table and public trace links above describe the original V4 run. The notebook preserves the rerun's answers, measurements, and trace-readback statuses. Private LangSmith trace URLs were omitted from the public notebook. The rerun summary recorded eight answers and eight verified traces. Its follow-up was 211 words.
