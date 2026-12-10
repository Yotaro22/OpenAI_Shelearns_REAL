# Code guide

## What this agent does

This app answers questions about a fictional airline using three local tables.
It can read flight records, calculate measures such as seat occupancy, and label passenger comments as positive or negative.
It shows a plan of actions, the tools used, and a review of whether the answer is supported by the returned data.

## Every file in the repo

This inventory covers every file reported by `git ls-files` when the guide was written, plus this new guide.
"Starter" means supplied with the workshop; numbered stages identify the parts implemented during the exercises.

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `.agents/skills/explain-code/SKILL.md` | Skill | Instructions for creating this guide with real code excerpts. | Starter; used in 6 |
| `.agents/skills/preflight-check/SKILL.md` | Skill | Read-only checks before the student publishes to GitHub. | Starter |
| `.agents/skills/tutor/SKILL.md` | Skill | A short explanation format for beginner questions; does not edit files. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Skill | Workflow for building exactly one stage and testing it. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Stage specification | Catalogue and row tools: allowed files, requirements, checks and practice prompts. | Starter; specifies 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Stage specification | ReAct loop: allowed files, requirements, checks and practice prompts. | Starter; specifies 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Stage specification | Planning and feature engineering: allowed files, requirements, checks and practice prompts. | Starter; specifies 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Stage specification | Sentiment model: allowed files, requirements, checks and practice prompts. | Starter; specifies 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Stage specification | LLM-as-a-judge: allowed files, requirements, checks and practice prompts. | Starter; specifies 5 |
| `.agents/skills/workshop-stage/references/stage-6.md` | Stage specification | Code guide: allowed files, requirements, checks and practice prompts. | Starter; specifies 6 |
| `.codex/hooks.json` | Safety | Registers session reminders and checks before selected tools run. | Starter |
| `.codex/hooks/guard.py` | Safety | Checks hook input against rules for secrets, tests, dependencies and publishing. | Starter |
| `.env.example` | Configuration | Placeholder OpenRouter and Hugging Face settings; see provider mismatch below. | Starter |
| `.gitattributes` | Configuration | Automatic text detection and line-ending normalisation. | Starter |
| `.gitignore` | Safety | Excludes secrets, virtual environments and generated caches from ordinary Git tracking. | Starter |
| `AGENTS.md` | Instructions | Stage scope, coding rules and teaching requirements. | Starter |
| `HANDBOOK.md` | Documentation | Workshop concepts, stages, publishing and troubleshooting. | Starter |
| `README.md` | Documentation | Overview, quick start, endpoints and synthetic-data notice. | Starter |
| `SETUP.md` | Documentation | Account and laptop setup for Mac and Windows. | Starter |
| `app/__init__.py` | Package | Empty file marking the app package. | Starter |
| `app/graph.py` | Orchestration | Plan, tool loop, judge, answer and bounded graph runner. | 2, 3, 5; runner supplied |
| `app/llm.py` | Model access | Creates the OpenAI client and wraps Responses calls and structured parsing. | Starter |
| `app/main.py` | API | Serves the page, reports health and turns chat requests into graph runs. | Starter |
| `app/predict.py` | Prediction | Hugging Face classification with a supplied keyword fallback. | 4; fallback supplied |
| `app/schemas.py` | Contracts | Pydantic shapes for requests, arguments, plans, verdicts and state. | Starter |
| `app/static/index.html` | Interface | HTML, CSS and JavaScript chat page with prompts and expandable traces. | Starter |
| `app/tools.py` | Tools | CSV loading, filters, catalogue, calculations, sentiment and tool registry. | 1, 3, 4; infrastructure supplied |
| `data/feedback.csv` | Data | 72 synthetic comments linked to flights, routes, dates and cabins. | Starter |
| `data/flights.csv` | Data | 120 synthetic flights dated September 2026, including capacity, fares and delays. | Starter |
| `data/routes.csv` | Data | 8 synthetic routes with cities, distance, launch year and aircraft. | Starter |
| `pyproject.toml` | Configuration | Python requirement, dependencies and pytest settings. | Starter |
| `submission-qr.png` | Workshop asset | QR image displayed by the handbook beside its submission-form link. | Starter |
| `tests/test_stages.py` | Tests | 13 stage checks; model calls are replaced with scripted fakes. | Starter |
| `uv.lock` | Configuration | Resolved dependency versions, sources and distribution hashes. | Starter |
| `CODE_GUIDE.md` | Documentation | This map of the files and implemented workflows. | 6 |

Local secrets and generated folders such as `.venv/`, `__pycache__/` and `.pytest_cache/` are not source files in this inventory. No secret values are included here.

### Configuration matches the implementation, not every workshop description

`app/llm.py` currently creates `AsyncOpenAI()` and requires `OPENAI_API_KEY`. It reads `OPENAI_MODEL` (default `gpt-6-luna`) and optional `OPENAI_REASONING_EFFORT`; it does not explicitly configure an OpenRouter base URL or read `OPENROUTER_*` settings. However, `.env.example`, the setup documents and some stage descriptions describe OpenRouter. Copying that template alone therefore does not supply the key variable this implementation expects. Stage 6 documents this mismatch without changing runtime code or configuration.

`app/predict.py` separately reads `HF_MODEL` and reads `HF_TOKEN` when classification is requested. The health endpoint returns a model name and an OK status without testing credentials or calling either external service. Automated tests use fake language-model responses and the offline sentiment fallback, so passing tests does not prove live API access works.

## The journey of one question

For "What is the average load factor for each route?", the path is:

1. `index` in `app/main.py` serves `app/static/index.html`. Its JavaScript `ask` function sends the question as JSON to `/api/chat`.
2. `ChatRequest` in `app/schemas.py` validates the message length. `chat` in `app/main.py` calls `run_graph(request.message)`.
3. `run_graph` in `app/graph.py` creates a new `AgentState` and starts at `plan`. Each request starts fresh; previous visible chat messages are not sent by the browser.
4. `plan_node` calls `llm.parse` with the `Plan` model. It stores a short list of intended tool steps, logs it and seeds the conversation with the question and plan. This visible action plan is not a transcript of private model reasoning.
5. `act_node` calls `llm.respond` with tool schemas. The model may request `describe_table` to inspect columns, then `compute`; the exact sequence is chosen by the model.
6. `run_tool` validates the JSON arguments with `ComputeArgs` and calls `compute`. For this question, a suitable calculation derives `load_factor = passengers / seats`, groups by `route`, and takes `mean` of `load_factor`.
7. `compute` uses copies of filtered CSV rows, calculates the new column, and calls `_aggregate` for each route. This is the mean of individual flight ratios; the tool returns fractions unless a further derivation multiplies them by 100.
8. `act_node` appends the full tool result to the model conversation and records a preview for the interface and judge. It repeats until the model supplies a draft or reaches its round limit.
9. `judge_node` asks `llm.parse` for a `Verdict` using the question, tool previews and draft. An unsupported answer can return to `act` once; after that, the graph proceeds even if the verdict remains negative.
10. `answer_node` copies the draft into `final_answer`; `chat` returns a `ChatResponse`. In the browser, `ask` displays the answer and `renderTrace` shows the plan, tool names and arguments, judge badge and graph path.

The available flights cover September 2026. A question about March 2025 has no matching rows; no observations must not be described as a measured zero load factor.

## Key workflows with code

Excerpts below are copied from the current files. Each block contains fewer than 25 lines; longer functions are shown in separate pieces.

### Tools and their schemas

A tool is a normal function registered with its name, description and argument model. `tool_schemas` turns these models into JSON descriptions for the language model, while `_inline_refs` expands nested definitions. `run_tool` validates the requested arguments before executing the function and converts the listed validation, lookup and unfinished-tool errors into dictionaries.

`app/tools.py` - TOOLS registry:

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

`app/tools.py` - tool_schemas:

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]
```

`app/tools.py` - run_tool:

```python
def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
    except NotImplementedError:
        return {"error": f"Tool '{name}' has not been built yet. Finish its workshop stage."}
    except (ValidationError, ValueError, KeyError, json.JSONDecodeError) as exc:
        return {"error": f"{type(exc).__name__}: {exc}"}
```

### The ReAct loop

ReAct is a repeated cycle of choosing an action, running a tool and observing its result. The model output stays in the conversation, and each tool response is linked to its request by `call_id`. When there are no tool calls, the draft goes to the judge; six rounds without an answer produce a limit message.

`app/graph.py` - act_node: model turn:

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"
```

`app/graph.py` - act_node: tool execution and recording:

```python
        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
            state.messages.append({
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": result_text,
            })
            state.tool_calls.append(ToolCallRecord(
                tool=call.name,
                arguments=json.loads(call.arguments or "{}"),
                result_preview=result_text[:400],
            ))
            state.log("act", f"called {call.name}")
```

### Planning with structured output

`Plan` defines the shape of a short action plan, and `PlanStep` names a tool and its purpose. `llm.parse` asks for that Pydantic shape, and `plan_node` stores it for the following tool loop. The plan provides an inspectable outline of intended actions, rather than hidden reasoning.

`app/schemas.py` - PlanStep and Plan models:

```python
class PlanStep(BaseModel):
    step: int
    tool: ToolName
    purpose: str


class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

`app/llm.py` - parse:

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

`app/graph.py` - plan_node:

```python
async def plan_node(state: AgentState) -> str:
    """Write a structured list of tool steps before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{s.step}. {s.tool}: {s.purpose}" for s in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

### Feature engineering

`compute` builds useful columns such as passengers divided by seats on copies of rows, so the cached source table stays unchanged. `_operand` accepts a column or numeric text, and `_aggregate` supports count, sum, mean, min and max, rounding sum and mean to four decimal places. Derivations run in order, division by zero yields `0.0`, and an empty ungrouped aggregation also returns zero, so check `rows_used` before interpreting the result.

`app/tools.py` - _operand:

```python
def _operand(row: dict, token: str) -> float:
    """Read a number from a column or from the supplied text."""
    if token in row:
        return float(row[token])
    try:
        return float(token)
    except ValueError:
        raise ValueError(f"'{token}' is neither a column nor a number")
```

`app/tools.py` - _aggregate:

```python
def _aggregate(values: list[float], how: str) -> float:
    """Summarise numbers using the requested calculation."""
    if how == "count":
        return len(values)
    if not values:
        return 0.0
    if how == "sum":
        return round(sum(values), 4)
    if how == "mean":
        return round(sum(values) / len(values), 4)
    if how == "min":
        return min(values)
    if how == "max":
        return max(values)
    raise ValueError(f"Unknown aggregate '{how}'")
```

`app/tools.py` - compute: derivation:

```python
    rows = [dict(r) for r in apply_filters(load_table(args.table), args.filters)]
    for d in args.derive:
        for row in rows:
            a = _operand(row, d.left)
            b = _operand(row, d.right)
            if d.op == "add":
                row[d.name] = a + b
            elif d.op == "subtract":
                row[d.name] = a - b
            elif d.op == "multiply":
                row[d.name] = a * b
            elif d.op == "divide":
                row[d.name] = a / b if b != 0 else 0.0

    if rows and args.column not in rows[0]:
        raise ValueError(f"Unknown column '{args.column}'")
```

`app/tools.py` - compute: grouping:

```python
    if args.group_by is None:
        values = []
        for row in rows:
            values.append(1.0 if args.aggregate == "count" else float(row[args.column]))
        result = _aggregate(values, args.aggregate)
    else:
        groups: dict[str, list[float]] = {}
        for row in rows:
            group = str(row[args.group_by])
            value = 1.0 if args.aggregate == "count" else float(row[args.column])
            groups.setdefault(group, []).append(value)
        result = {
            group: _aggregate(values, args.aggregate)
            for group, values in sorted(groups.items())
        }
```

### The predictive model

`classify_comments` uses Hugging Face when a token is available, returning one label and score per comment; exceptions or a missing token lead to the supplied keyword fallback. `predict_sentiment` applies filters and a limit, attaches labels to feedback identifiers, counts them and reports the negative fraction together with `model_source`. The fallback treats ties as positive and its score is a word-count heuristic, not a calibrated probability; the default limit is 25 and maximum is 50 comments.

`app/predict.py` - classify_comments:

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({
                    "label": top.label.upper(),
                    "score": round(float(top.score), 3),
                })
            return results, f"huggingface:{HF_MODEL}"
        except Exception as exc:
            print(f"[predict] Hugging Face call failed, using fallback: {exc}")
    return [_fallback(c) for c in comments], "fallback"
```

`app/tools.py` - predict_sentiment: classification and counts:

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[:args.limit]
    predictions, source = classify_comments([r["comment"] for r in rows])
    per_row = []
    counts: dict[str, int] = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1
    total = len(per_row)
```

`app/tools.py` - predict_sentiment: result:

```python
        "model_source": source,
        "rows_scored": total,
        "counts": counts,
        "share_negative": round(counts.get("NEGATIVE", 0) / total, 3) if total else 0.0,
        "predictions": per_row,
    }
```

### LLM-as-a-judge

`judge_node` asks a model whether the draft is supported by the recorded tool results, using the `Verdict` shape. It allows one revision and preserves the final verdict so the interface can display an unsupported answer as such. The judge sees only the first 400 characters of each recorded result, and its model-based verdict is a check rather than proof of correctness.

`app/schemas.py` - Verdict model:

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

`app/graph.py` - judge_node:

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    evidence = "\n".join(
        f"- {c.tool}({c.arguments}) -> {c.result_preview}" for c in state.tool_calls
    ) or "- (no tools called)"
    prompt = f"Question: {state.question}\n\nTool results:\n{evidence}\n\nDraft answer:\n{state.draft_answer}"
    state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
    state.log(
        "judge",
        f"grounded={state.verdict.grounded} score={state.verdict.score}: {state.verdict.feedback}",
    )
    if not state.verdict.grounded and state.revisions < MAX_REVISIONS:
        state.revisions += 1
        state.messages.append({
            "role": "user",
            "content": f"A reviewer rejected your answer: {state.verdict.feedback} Use the tools to fix it.",
        })
        return "act"
    return "answer"
```

### Graph orchestration and state

`NODES` maps names to functions, while `run_graph` follows the next name returned by each function. `AgentState` keeps the question, messages, plan, tool records, draft, verdict and trace together during one request. `answer_node` finalises the draft, and a separate eight-step limit bounds the graph.

`app/graph.py` - NODES registry:

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}
```

`app/graph.py` - run_graph:

```python
async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

`app/schemas.py` - AgentState fields and log:

```python
    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None

    def log(self, node: str, detail: str) -> None:
        self.trace.append(TraceStep(node=node, detail=detail))
```

`app/graph.py` - answer_node:

```python
async def answer_node(state: AgentState) -> str:
    """Finish: copy the draft into the final answer."""
    state.final_answer = state.draft_answer or "No answer was produced."
    state.log("answer", "done")
    return "END"
```

### Async Python

`async def` declares a function that can pause at `await` while another request makes progress. `llm.respond` awaits network work, and `asyncio.to_thread` runs blocking tool functions away from the event loop. Tools in a single response are still processed sequentially because the loop awaits each one.

`app/llm.py` - respond:

```python
async def respond(instructions: str, input_items: list[Any], tools: list[dict]) -> Any:
    """One turn of the ReAct loop: the model either calls tools or answers."""
    return await get_client().responses.create(
        instructions=instructions,
        input=input_items,
        tools=tools,
        tool_choice="auto",
        **_common_params(),
    )
```

`app/graph.py` - act_node: thread handoff:

```python
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```

### Safety

The ignore rules keep ordinary Git operations from adding local secrets and generated files, while the hook checks selected shell and patch inputs against regular expressions. Hook enforcement depends on the configured tool names and input fields: this script checks `Bash` and `apply_patch` with a `command` field, so it is not a universal filesystem restriction. The runtime separately validates tool arguments, restricts table names, and bounds execution, but these controls do not guarantee factual answers or prevent every exception.

`.gitignore` - secret ignore rules:

```gitignore
# Secrets: never commit these
.env
.env.*
!.env.example
```

`.codex/hooks/guard.py` - module-level rule enforcement:

```python
rules = SHELL_RULES if tool == "Bash" else PATCH_RULES if tool == "apply_patch" else []
for pattern, reason in rules:
    if re.search(pattern, command):
        print(reason, file=sys.stderr)
        sys.exit(2)

sys.exit(0)
```

`app/graph.py` - module-level execution limits:

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

`ReadRowsArgs` permits 1-200 rows, `PredictSentimentArgs` permits 1-50 comments, and `ChatRequest` permits 1-2000 characters. The model reply limit is 8000 output tokens in `app/llm.py`. The workshop requires the student to commit and push themselves and keeps the tests unchanged.

## Glossary

- **Agent:** a model connected to a program that can run tools before answering.
- **Tool:** a named Python function the model can request.
- **Schema:** a description of the fields and types a value must have.
- **Pydantic:** the library used here to validate those fields and types.
- **JSON:** a text format for passing objects and lists between programs.
- **API endpoint:** a web address that accepts a request and returns a result.
- **ReAct loop:** repeated tool requests, execution and observations before an answer.
- **Structured output:** a model reply constrained to a defined data shape.
- **Feature engineering:** creating a useful column from existing data.
- **Aggregation:** reducing several values to a summary such as a mean or count.
- **Sentiment classification:** predicting whether a comment is positive or negative.
- **Fallback:** an alternative implementation used when the preferred service is unavailable.
- **Grounded:** supported by the evidence supplied to the reviewer.
- **Graph node:** one named step that returns the name of the next step.
- **Async:** allowing a function to pause while waiting without occupying the event loop.

## Three things to try next

These are optional exercises for after the workshop, not changes made by stage 6.

1. In `app/static/index.html`, add a suggested question to `PROMPTS`, such as "What is the average fuel per passenger for each route?", then refresh and try it.
2. In `app/graph.py`, change the final answer-length instruction from 2-5 sentences to 2-3, then compare the same question before and after. Treat model wording as variable.
3. In `app/predict.py`, add one positive word to `POSITIVE_WORDS`, then call `_fallback` on a comment containing that word and compare the result. Run `uv run pytest -k stage4` after the edit.

To read this guide in VS Code, open `CODE_GUIDE.md` and press **Ctrl+Shift+V** on Windows or **Cmd+Shift+V** on Mac. Before publishing, ask for `$preflight-check`; the student performs the Git commit and push.
