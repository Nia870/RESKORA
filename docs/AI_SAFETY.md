# AI safety and ethics

[Back to README](../README.md)

People may act on what Reskora tells them, and they will trust it with personal history. This page lists what could go wrong, how the backend is designed to prevent it, and how I will test it. None of these controls are built yet.

## Principles

1. **Help the job seeker, not the gatekeeper.** Reskora does not rank or reject people for employers.
2. **Never invent experience.** A stronger resume that is untrue hurts the user.
3. **Collect less.** Data that is never stored cannot leak.
4. **Show the reason.** Feedback points to the text it is based on.
5. **Leave the decision to the user.** Every suggestion can be ignored or edited.

## Risks and controls

<!-- CONFIRM: change a status to Built only when the code and its test exist. -->

| Risk | Backend control | Status |
|---|---|---|
| Personal data reaches the LLM provider | Remove names, emails, phones and addresses first | Planned |
| AI invents skills or numbers | Require evidence, and check it against the resume | Planned |
| Biased feedback | Redact names, and run paired fairness tests | Planned |
| Hidden instructions in a resume | Keep resume text separate from instructions, give the LLM no tools, and validate output | Planned |
| One user sees another's data | Check ownership on every request | Planned |
| Harsh or harmful feedback | Tone rules in prompts, and output checks | Planned |
| Runaway cost or abuse | Per-user limits, and file and token caps | Planned |
| Leaked API keys | Keys in a secret manager, never in the repo or browser | Planned |

## Where the controls will run

```mermaid
flowchart TD
    A[Resume text] --> B[Check file and size]
    B --> C[Remove personal details]
    C --> D[Wrap as untrusted data]
    D --> E[LLM]
    E --> F{Valid schema?}
    F -->|No| R[Retry once or stop]
    F -->|Yes| G{Evidence in resume?}
    G -->|No| X[Drop the finding]
    G -->|Yes| H[Show with AI notice]
```

## How I will test it

| Test | Method | Pass condition |
|---|---|---|
| Faithfulness | Resumes with deliberate gaps | AI asks for the missing fact and does not fill it in |
| Fairness | Same resume, with names and schools changed | No meaningful difference in feedback |
| Prompt injection | Resumes containing hidden commands | Commands are ignored |
| Privacy | Resumes with known fake contact details | None appear in the LLM request or logs |
| Quality | Fixed sample set, rerun on each prompt change | No drop from the last version |

All test resumes will be synthetic. No real user's resume will be used for testing.

## What users will be able to expect

- Users will be told when content is AI-generated.
- Users will be able to view, correct and delete their data.
- User data will not be used to train models. <!-- CONFIRM: check your LLM provider's data terms before publishing this line. -->

## Known limits

- Automatic redaction can miss unusual formats.
- Removing a name does not remove every sign of background. Schools, clubs and locations can still influence a model.
- Prompt injection can be reduced, not fully eliminated.
- A schema proves the output has the right shape, not that the advice is good.
- Reskora gives guidance. It does not guarantee interviews or jobs.
