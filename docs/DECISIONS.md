# Design decisions

[Back to README](../README.md)

These are the decisions I made before writing code. Each entry covers my choice, the reason, and what it costs. I will update an entry if building proves it wrong.

<!-- CONFIRM: these reasons are a draft. Edit any that were not your real thinking. -->

## 1. Use an LLM API instead of training a model

**Choice:** call an existing LLM through its API.

| Option | Why or why not |
|---|---|
| Train from scratch | Needs data, compute and time that do not fit this product |
| Fine-tune a model | Worth revisiting if prompting falls short, but needs quality training data |
| Self-host an open model | More control over data, but more infrastructure to run |
| **LLM API** | Fastest route to a useful product, so effort goes into features and safety |

**Tradeoff:** Reskora depends on an outside provider for price, uptime and data handling. The gateway in decision 3 reduces that risk.

## 2. Which LLM

<!-- CONFIRM: if you already picked a model, replace this section with the model and your reason. -->

**Choice:** not final. I will test candidate models on the same synthetic resumes before committing to one.

| What I will compare | Why it matters here |
|---|---|
| Structured output | Every response must match a schema |
| Faithfulness | It must not invent resume experience |
| Data terms | Resumes contain personal information |
| Cost per analysis | Job seekers need an affordable product |
| Speed | Mock interviews need to feel responsive |

Faithfulness and data terms come first. A cheaper or faster model that fails either one is ruled out.

## 3. Send every LLM call through one gateway

**Choice:** features call an internal gateway, never the provider's SDK.

**Why:** redaction, timeouts, cost tracking and logging happen in one place, so a new feature cannot skip them by accident.

**Tradeoff:** one more layer to maintain, and provider-specific features take extra work to use.

## 4. Python and FastAPI for the backend

**Choice:** a separate Python service instead of putting all logic in Next.js.

**Why:** Python has strong libraries for document parsing and AI evaluation. FastAPI uses Pydantic, so the same tool validates API requests and LLM output.

**Tradeoff:** two languages and two deployments instead of one.

## 5. Next.js for the frontend

**Choice:** Next.js with React.

**Why:** public pages can be server-rendered, and the app itself stays interactive.

**Tradeoff:** more framework to learn than a plain React app.

## 6. Google Cloud and Firebase

**Choice:** managed services for hosting and data.

**Why:** as a solo developer, I would rather spend time on the product than on running servers.

**Tradeoff:** moving to another cloud later would take real work. Keeping database access in its own layer limits how much code would change.

## 7. Structured output instead of free text

**Choice:** the LLM returns JSON that matches a schema.

**Why:** structured data can be validated, tested and reused by other modules.

**Tradeoff:** stricter output sometimes needs a retry, which adds time and cost.
