<img src="profile-banner.svg" width="960" alt="Sheraz Zafar, Product and Systems Engineering. Pakistan · Remote." />

# Sheraz Zafar

**Senior Full-Stack & Systems Engineer** · 5+ years in production software · Pakistan / Remote

I build operational software: the screens people use to do their work, the APIs and jobs behind them, and the checks that catch bad data before it becomes someone else’s problem.

**[Portfolio & case studies](https://www.sherazdevsolutions.com/)** · **[Work with me](https://www.sherazdevsolutions.com/hire/)** · [LinkedIn](https://www.linkedin.com/in/sheraz-zafar-3a166321b/)

[Selected work](#selected-engineering-work) · [Open source](#open-source-workbench) · [Toolkit](#engineering-toolkit)

---

## Selected engineering work

### 01 / Inventory, access & reporting

Built QR inventory and branch-level stock flows in **Next.js** against **Django** services. Implemented owner and role-management screens, delivered **seven admin reports** with drill-downs and CSV exports, and traced reconciliation discrepancies across the dashboard and backend.

### 02 / Multi-tenant SaaS & data workflows

Built tenant isolation, authentication, dashboards, and background processing with **NestJS, PostgreSQL, Redis, and Next.js**. Separately shipped PDF and spreadsheet ingestion and deterministic quote comparisons for a logistics product.

### 03 / Partner operations & real-time integrations

Coordinated delivery for a partner portal and built role-based navigation, signed image uploads, and admin tools. Built voice and telephony integrations, and debugged session behavior when a WebSocket reconnected with an expired token.

*Client code and data stay private. The public repositories below are standalone examples.*

---

## Open-source workbench

**[CSV Reconcile ↗](https://github.com/sheraz-zafar/csv-reconcile)** · `Python`  
Compare two exports by business keys, not row order. Report additions, missing records, and changed values.

**[Voice Turn Lab ↗](https://github.com/sheraz-zafar/voice-turn-lab)** · `Real-time systems`  
Break voice latency down by stage and surface interrupted or incomplete turns.

**[Cited Document Retrieval ↗](https://github.com/sheraz-zafar/cited-document-retrieval-reference)** · `Applied AI`  
Rank passages, attach source citations, and abstain when the evidence is weak.

**[WAV Intake Check ↗](https://github.com/sheraz-zafar/wav-intake-check)** · `Audio tooling`  
Catch format, sample-rate, silence, and clipping issues before transcription.

<details>
<summary><strong>Try a CSV Reconcile example</strong></summary>

From the repository, run with Python 3.9 or newer. No dependencies to install:

```bash
python3 reconcile.py before.csv after.csv --key warehouse --key sku --decimal price
```

</details>

## Engineering toolkit

**Product UI** · TypeScript, React, Next.js  
**Backend & data** · Node.js, NestJS, Django, Laravel, PostgreSQL, Redis, BullMQ  
**Real-time & delivery** · WebRTC, WebSockets, Docker, AWS, Linux, CI/CD
