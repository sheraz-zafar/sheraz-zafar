<picture><img width="960" src="./profile-banner.svg" alt="Sheraz Zafar | Senior Full-Stack &amp; Systems Engineer"></picture>

[**Portfolio & case studies**](https://www.sherazdevsolutions.com/) · [**Open-source tools**](#open-source-tools) · [**LinkedIn**](https://www.linkedin.com/in/sheraz-zafar-3a166321b/) · [**Work with me**](https://www.sherazdevsolutions.com/hire/)

## What I build

I’m Sheraz Zafar, a senior full-stack and systems engineer based in Pakistan, working remotely. Across 5+ years of product engineering, I’ve worked from the operator’s screen down to the database and through the failures that happen after release.

| Selected work | What I owned |
| --- | --- |
| **Enterprise software & computer vision** | Coordinated delivery of a partner portal and implemented role-based navigation and admin workflows. On a separate product, built camera-monitoring interfaces and integrated detection webhooks. |
| **Multi-tenant SaaS** | Built tenant isolation, authentication, real-time dashboards, and backend data processing with NestJS, PostgreSQL, Redis, and Next.js. |
| **Voice & real-time integrations** | Built voice and telephony workflows and debugged an expired-token reconnect issue that could leave the UI and backend session out of sync. See the [independent recovery lab](https://github.com/sheraz-zafar/realtime-session-recovery-lab) for a runnable synthetic example. |
| **Document workflows** | Shipped PDF and spreadsheet ingestion and repeatable quote comparisons for a logistics product. |
| **Inventory, permissions & reporting** | Built QR inventory screens, owner and role-management flows, and seven admin reports with filters and CSV exports. Traced discrepancies between dashboard totals and backend records. |

Client code and data stay private. The repositories below use independent implementations and synthetic examples.

## Open-source tools

**New: [Reliability Field Labs](https://github.com/sheraz-zafar/reliability-field-labs)** — Go admission control for slow dependencies and Rust replay checkpoints for out-of-order workers. Both use synthetic workloads and have reproducible tests.

| Project | Start here if… |
| --- | --- |
| [JSON Contract Diff](https://github.com/sheraz-zafar/json-contract-diff) | You want a readable diff of API response shapes without printing sample values. |
| [Retry Budget](https://github.com/sheraz-zafar/retry-budget) | You need to check how many full attempts fit before a deadline. |
| [CSV Reconcile](https://github.com/sheraz-zafar/csv-reconcile) | Two exports disagree and you need the exact changes by business key. |
| [Voice Turn Lab](https://github.com/sheraz-zafar/voice-turn-lab) | A voice turn feels slow and you need to see which stage is responsible. |
| [Cited Document Retrieval](https://github.com/sheraz-zafar/cited-document-retrieval-reference) | You need a small runnable example of grounded retrieval that can abstain when evidence is weak. |
| [WAV Intake Check](https://github.com/sheraz-zafar/wav-intake-check) | You want to catch silence, clipping, or unsupported audio formats before transcription. |

**Usually working with:** TypeScript, React and Next.js on the product side; NestJS, Django or Laravel behind the interface; PostgreSQL, Redis, WebSockets, WebRTC, Docker and cloud delivery where the work calls for them.

**Additional languages and mobile frameworks:** I also work with Go, Rust, Kotlin, React Native, and Flutter when they fit the project. The case studies and repositories describe the stack used in each build.


## Production case study

[Multi-location POS reporting](https://www.sherazdevsolutions.com/case-studies/pos-saas-reporting/) documents my frontend ownership of seven admin reporting screens with filters and CSV exports. It separates production work from a runnable, synthetic CSV reconciliation example.


## Flagship SaaS reference

[Run the SaaS Reliability Reference](https://github.com/sheraz-zafar/saas-reliability-reference): a synthetic Next.js and PostgreSQL workspace with tenant isolation, RBAC, Stripe test billing, and durable job recovery.
