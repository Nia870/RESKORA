# Reskora

**An AI-powered career-readiness platform.** Reskora will review a resume, build a personalized skill roadmap, and run mock interviews.

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)

> **Status: design phase.** The architecture is planned and the code is not built yet. This repo explains how I will build Reskora and why, and it will be updated as each phase is finished.

## The problem

<!-- CONFIRM: rewrite in your own words. Who did you see struggling with this? -->
Career help is scattered. A job seeker gets resume feedback in one place, skill advice in another, and interview practice in a third, and none of them share context. Reskora is designed to connect the three, so what the resume shows can shape the roadmap and the interview.

## Planned architecture

```mermaid
flowchart LR
    U[User] --> FE[Next.js frontend]
    FE -->|HTTPS + ID token| API[FastAPI backend]
    FE -.->|sign in| AUTH[Firebase Auth]
    API -->|verify token| AUTH
    API --> SVC[Feature services]
    SVC --> SAFE[AI safety layer]
    SAFE --> GW[LLM gateway]
    GW --> LLM[LLM API]
    SVC --> DB[(Firebase data)]
```

The frontend will never call the LLM. Every AI request will go through the backend, where it will be authenticated, stripped of personal details, validated, and logged without resume text.

## How I will build it, and why

| Decision | Short reason |
|---|---|
| Python and FastAPI backend | Strong AI libraries, typed request and response models |
| LLM API instead of training a model | Faster to a useful product, with no training on user resumes |
| One gateway for all LLM calls | Safety rules live in one place, and the provider can be swapped |
| Structured output, not free text | Responses can be checked before a user sees them |
| Google Cloud and Firebase | Managed hosting, sign-in and data for a one-person team |

Full reasoning, alternatives and tradeoffs: **[Design decisions](docs/DECISIONS.md)**

## Build plan

I will build one complete feature first, then expand. Safety comes before the second feature, not after launch.

| Phase | What I will build | Done when |
|---|---|---|
| 1. Foundation | FastAPI backend, sign-in, database, deployment | A signed-in user can reach a live, protected endpoint |
| 2. LLM gateway | One provider connection, output schemas, usage limits | A test prompt returns validated JSON |
| 3. Resume analysis | Upload, text extraction, redaction, feedback | A synthetic resume gets feedback tied to its own text |
| 4. Safety testing | Faithfulness, fairness, privacy and injection tests | All tests run automatically on every prompt change |
| 5. Skill roadmap | Career profile and target-role steps | A roadmap uses the resume results |
| 6. Mock interviews | Role-based questions and feedback | Weak areas feed back into the roadmap |

## AI safety and ethics

Reskora handles resumes and gives advice that can affect someone's career, so safety is part of the design from the start:

- **Privacy:** contact details will be removed before text reaches the LLM
- **Honesty:** the AI may improve wording, but may not invent experience
- **Fairness:** the same resume will be tested under different names to look for bias
- **Security:** resume text will be treated as data, never as instructions
- **Human control:** Reskora will advise the job seeker and will not score people for employers

Risks, controls and test plan: **[AI safety and ethics](docs/AI_SAFETY.md)**

## Project status

<!-- CONFIRM: add your other seven roadmap modules. -->

| Module | What it does | Status |
|---|---|---|
| Resume analysis | Structured feedback on a resume | Planned |
| Skill roadmap | Steps from current skills to a target role | Planned |
| Mock interviews | Role-based questions with feedback | Planned |

These are the first three of a 10-module roadmap.

## Documentation

| Document | What's inside |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | Components, request flow, data, failure handling |
| [Design decisions](docs/DECISIONS.md) | What I chose, what I rejected, and why |
| [AI safety and ethics](docs/AI_SAFETY.md) | Risks, controls, and how they will be tested |

## Author

**Synia**, Founder and Developer
<!-- CONFIRM: add your last name, LinkedIn and demo link. -->
