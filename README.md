# Sheraz Zafar

![Sheraz Zafar: Senior Full-Stack & Systems Engineer](profile-banner.svg)

I build and maintain SaaS products, with a focus on the parts that are hard to get right in production: tenant boundaries, real-time workflows, data reconciliation, and safe handovers.

[Portfolio](https://www.sherazdevsolutions.com/) · [Hire me](https://www.sherazdevsolutions.com/hire/) · [LinkedIn](https://www.linkedin.com/in/sheraz-zafar-3a166321b/)

## Start here

| If you're working on… | Try this |
| --- | --- |
| A voice app that feels slow or drops turns | [Voice Turn Lab](https://github.com/sheraz-zafar/voice-turn-lab) breaks down latency by stage and surfaces interrupted or incomplete turns. |
| Audio that fails before it reaches transcription | [WAV Intake Check](https://github.com/sheraz-zafar/wav-intake-check) checks sample rate, format, silence, and clipping. |
| A data migration or handover with two CSV exports to compare | [CSV Reconcile](https://github.com/sheraz-zafar/csv-reconcile) uses business keys instead of row order and reports added, missing, and changed records. |
| Retrieval that needs to cite evidence or abstain | [Cited Document Retrieval Reference](https://github.com/sheraz-zafar/cited-document-retrieval-reference) demonstrates passage ranking, source citations, and what to do when evidence is weak. |

### Try CSV Reconcile

From the [repository](https://github.com/sheraz-zafar/csv-reconcile), run the example with Python 3.9 or newer. No dependencies to install.

```bash
python3 reconcile.py before.csv after.csv --key warehouse --key sku --decimal price
```

The example shows one added row, one missing row, one changed record, and two unchanged rows. For a bug report, share a small synthetic input and what you expected to see. Don't attach production exports.

## How I work

- **Product systems:** Model roles and branch-level access alongside the workflow they protect, not as an afterthought.
- **Backend and data:** Build APIs and background workflows with TypeScript, NestJS, PostgreSQL, and Redis. My production work also includes Django and Laravel.
- **Reliability:** Reproduce one failure, preserve an example, and make the result checkable before changing more of the system.
- **Real-time and AI:** Treat latency, partial failures, and evidence quality as product behavior, not just infrastructure metrics.

I'm interested in remote engineering work and scoped engagements on existing products. If you're handing over a system, send me the workflow that needs to work first and what a good outcome looks like.
