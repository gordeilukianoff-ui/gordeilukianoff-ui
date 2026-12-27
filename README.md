# Senior Full-Stack Software Engineer

**Python · FastAPI · PostgreSQL · TypeScript · React**

I’m the CEO and creator of [PACT Software](https://pact.software). I wrote most of the code myself and own the architecture, testing and deployment. I started working in QA automation at 17. Today I build full-stack products where a wrong answer can change someone’s pay.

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

- **2026–present · PACT Software · CEO & Creator, Full-Stack Software Engineer**  
  I build the product from business requirements through deployment and production support.
- **2025–present · PACT Producer Agency · CEO**  
  I oversee live production and quality control for webcam studios.

## Education

- **2021–2024 · IThub College** · Frontend and Backend Development
- **2019–2021 · Kutafin Moscow State Law University (MSAL), Institute of Continuing Education** · Law (secondary vocational education)

## Open to work

I’m interested in senior full-stack and applied AI engineering roles, especially projects involving test automation, reliable AI workflows and financial software.

[LinkedIn](https://www.linkedin.com/in/gordeilukianoff/)
