# Architecture

[Back to README](../README.md)

This is the design I will build from. Nothing on this page is implemented yet. The [build plan](../README.md#build-plan) shows the order of work.

## Design goals

1. **Keep AI behind the backend.** Keys, prompts and safety checks never reach the browser.
2. **Treat LLM output as untrusted.** Check it before saving or showing it.
3. **Keep the provider replaceable.** Changing models should not mean rewriting features.
4. **Store as little personal data as possible.**

## Layers

| Layer | Responsibility | Does not do |
|---|---|---|
| Next.js frontend | Pages, forms, sign-in, showing results | Hold LLM keys or call the LLM |
| FastAPI routes | Verify identity, validate input, limit usage | Contain prompts or business logic |
| Feature services | Resume, roadmap and interview logic | Call a provider directly |
| AI safety layer | Redact personal details, check inputs and outputs | Decide product behavior |
| LLM gateway | Provider calls, timeouts, retries, cost tracking | Know about features |
| Data layer | Read and write user-owned records | Store data the feature does not need |

## Request flow: resume analysis

```mermaid
sequenceDiagram
    actor U as User
    participant FE as Next.js
    participant API as FastAPI
    participant S as Safety layer
    participant G as LLM gateway
    participant L as LLM API
    participant D as Database

    U->>FE: Upload resume
    FE->>API: File and ID token
    API->>API: Verify token, file type and size
    API->>API: Extract text
    API->>S: Raw text
    S->>S: Remove contact details
    S->>G: Redacted text and prompt version
    G->>L: Request structured output
    L-->>G: JSON response
    G-->>S: Response
    S->>S: Check schema and unsupported claims
    alt Passes checks
        S-->>API: Validated feedback
        API->>D: Save feedback
        API-->>FE: Feedback
    else Fails checks
        S->>G: Retry once
        Note over S,G: A second failure returns a clear error
    end
```

## How the modules share context

```mermaid
flowchart LR
    R[Resume analysis] -->|skills and evidence| P[Career profile]
    T[Target role] --> P
    P --> M[Skill roadmap]
    P --> I[Mock interview]
    I -->|weak areas| M
```

The career profile is structured data, not a saved chat. The user can read it, correct it and delete it.

## Example output contract

The LLM must return data in this shape. Anything else is rejected.

```python
from typing import Literal

from pydantic import BaseModel, Field


class Finding(BaseModel):
    category: Literal["impact", "clarity", "skills", "formatting"]
    evidence: str = Field(description="Exact text from the resume")
    suggestion: str
    needs_user_input: bool = Field(
        description="True when the fix needs a fact only the user knows"
    )


class ResumeAnalysis(BaseModel):
    summary: str
    findings: list[Finding] = Field(max_length=10)
```

`evidence` lets the backend confirm that the quoted text really appears in the resume. `needs_user_input` lets the AI ask for a missing number instead of inventing one.

## Planned backend structure

```text
backend/
├── app/
│   ├── api/          # Routes
│   ├── services/     # Resume, roadmap, interview
│   ├── ai/
│   │   ├── gateway.py
│   │   ├── prompts/  # Versioned prompt files
│   │   ├── safety/   # Redaction and output checks
│   │   └── schemas/  # Output contracts
│   ├── data/         # Database access
│   └── core/         # Settings, auth, logging
├── evals/            # Quality, safety and fairness tests
└── tests/
```

## When things fail

| Failure | Response |
|---|---|
| LLM is slow or down | Time out, retry once with a delay, then show a clear error |
| Output has the wrong shape | Retry once, then stop. Never show unchecked output |
| Evidence is not in the resume | Drop that finding |
| User reaches the usage limit | Return a limit message before any LLM cost |
| Resume has no readable text | Ask for a different file |

## Logging

**Logged:** request ID, feature, prompt version, model, latency, token count, check results.

**Not logged:** resume text, interview answers, names or contact details.
