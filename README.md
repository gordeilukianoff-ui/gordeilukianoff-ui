![PACT Software profile banner](./cover.png)

# Senior Full-Stack Software Engineer

**Python · FastAPI · PostgreSQL · TypeScript · React**

I’m the CEO and creator of [PACT Software](https://pact.software). I started in QA automation at 17. Today I build payroll and reporting tools that let people trace a payment back to the shift, the source figures and the rules behind it.

## Featured work

### [When Both Columns Balance](https://github.com/gordeilukianoff-ui/pact-ai-validation/tree/main/period-study)

[![DOI for 20,000 responses](https://zenodo.org/badge/DOI/10.5281/zenodo.25765332.svg)](https://doi.org/10.5281/zenodo.25765332)

OCR turned `$5,491.82` into `$491.82`. Two models agreed on the wrong payout across four versions of the same table. On 1,000 synthetic statements, I tested when swapping headers and values can expose a mistake and when the other rows are needed to catch it.

[Paper](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/period-study/paper.pdf) · [20,000 responses](https://huggingface.co/datasets/gordeilukianoff-ui/pact-period-selection-20k) · [Zenodo · 20,000 responses](https://doi.org/10.5281/zenodo.25765332) · [BibTeX](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/period-study/citation.bib)

### Pilot study · [pact-ai-validation](https://github.com/gordeilukianoff-ui/pact-ai-validation) · Which period did the model read?

A settlement has two payouts. Both balance. In [C11](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/scans/images/C11-print.png), moving only the headings changes the correct answer by $160.72. I tested Llama 3.2 1B, Gemma 3 1B and Qwen3.5 4B on synthetic statements with 144 OCR images and 624 recorded replies.

[The wrong payout balances. A 624-call test of three models and OCR](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/currency.md) · [Browse 624 responses](https://huggingface.co/datasets/gordeilukianoff-ui/pact-period-selection) · [Interactive replay](https://huggingface.co/spaces/gordeilukianoff-ui/pact-ai-validation) · [Reproduce the results](https://github.com/gordeilukianoff-ui/pact-ai-validation/tree/main/scans)

**Pilot dataset · 624 responses** · [Reporting-period selection in financial document extraction](https://doi.org/10.5281/zenodo.25754710) · Zenodo dataset, 2026 · [BibTeX](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/citation.bib)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25754710.svg)](https://doi.org/10.5281/zenodo.25754710)

Earlier work · [Currency and citation checks across 100 Qwen replies](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/contracts.md) · [840 controlled cases](https://github.com/gordeilukianoff-ui/pact-ai-validation/blob/main/evaluate.py)

### [pact-income](https://github.com/gordeilukianoff-ui/pact-income) · Shift reporting

Grouping shifts in one pass cut median runtime from 852 ms to 248 ms on 100,000 synthetic shifts. All output fields matched the baseline on this workload. The benchmark takes five measurements per version after warm-up.

[17 tests and benchmark instructions](https://github.com/gordeilukianoff-ui/pact-income#reproduce-the-checks) · [One-minute demo](https://github.com/gordeilukianoff-ui/pact-income/blob/main/demo.mp4) · [Engineering walkthrough](https://github.com/gordeilukianoff-ui/pact-income/blob/main/engineering.pdf)

### [pact-ledger](https://github.com/gordeilukianoff-ui/pact-ledger) · What happens when a retry arrives after month-end?

The original request returns the same transfer ID after close. A correction goes into an open month and leaves the earlier balance intact. This standalone SQLite example includes [13 tests](https://github.com/gordeilukianoff-ui/pact-ledger/blob/main/test_ledger.py) and a [stress run](https://github.com/gordeilukianoff-ui/pact-ledger/blob/main/stress.py) that repeats four races 50 times.

## PACT Software · Payroll and operations

One shift can generate earnings for up to five people. When someone asks how their share was calculated, they can trace each line of their payslip back to the original figures and the rules used to split them.

I took PACT from its first commit to a live server in two weeks. The project includes more than **2,600 automated tests** and a user interface in **five languages**.

| Engineering problem | How I solved it |
| --- | --- |
| Payroll and reconciliation | Calculate in integer cents, record entries in an append-only ledger and keep closed pay periods immutable. |
| AI-assisted data entry | Let a model propose an amount, verify it against the source text in code and require human confirmation. |
| Tenant isolation | Enforce access rules in the application and again in PostgreSQL with row-level security. Use passkeys and envelope encryption. |
| Architecture | Keep business domains in a modular monolith. Document the alternatives and trade-offs behind design decisions. |
| Release quality | Combine strict type checks, unit tests, database integration tests and browser tests with independent review. |
| Production operations | Deploy hardened containers, monitor the service and test encrypted backups by restoring them. |

### How I use AI

In the product, the model proposes an amount and the software checks whether it appears in the source. That check alone cannot tell a gross amount from a net payment when both are present. A person reviews the result before it reaches the ledger.

In development, I use coding agents for selected implementation tasks, independent review and testing. I decide what ships.

## Tools I work with

| Area | Stack |
| --- | --- |
| Backend | Python, FastAPI, PostgreSQL, Alembic |
| Frontend | TypeScript, React, Vite, WebGL2, web accessibility and reduced-motion support |
| AI and automation | multi-agent development, Whisper, Tesseract OCR, Telegram Bot API |
| Testing and static analysis | pytest, mypy, Vitest, Playwright, ESLint, Ruff |
| Infrastructure | Docker, Linux, Caddy, GitHub Actions |

## Experience

- **Dec 2026–present · PACT Software · CEO & Creator, Full-Stack Software Engineer**  
  I build the product from business requirements through deployment and production support.
- **Jan 2025–present · PACT Producer Agency · CEO**  
  I oversee live production and quality control for webcam studios.
- **2024–2025 · Russian Post (Почта России) · Software QA Automation Engineer**  
  I automated software tests for the Electronic Publications (Электронные издания) project.

## Education

- **2021–2024 · IThub College** · Frontend and Backend Development
- **2019–2021 · Kutafin Moscow State Law University (MSAL), Institute of Continuing Education** · Law (secondary vocational education)

**English** · Fluent in conversation

## Open to work

I’m interested in senior full-stack and applied AI engineering roles, especially projects involving test automation, reliable AI workflows and financial software.

[LinkedIn](https://www.linkedin.com/in/gordei-lukianoff-5b1b60458/)  ·  [glukianoff@pm.me](mailto:glukianoff@pm.me)
