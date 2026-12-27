# Senior Full-Stack Software Engineer

**Python · FastAPI · PostgreSQL · TypeScript · React**

I build software from the first business rule through deployment and production support. I started working in QA automation at 17. I still start a design review with two questions. What could go wrong? How would we catch it?

I created [Pact](https://pact.software) and wrote most of its code myself. I use AI agents for selected implementation tasks, independent code review and testing. I own the architecture and decide what ships.

## Pact · Payroll and operations software

One shift can generate earnings for up to five people. When someone asks how their share was calculated, they can trace each line of their payslip back to the original figures and the rules used to split them.

I took Pact from its first commit to a live server in two weeks. The project includes more than **2,600 automated tests** and a user interface in **five languages**.

| Engineering problem | How I solved it |
| --- | --- |
| Payroll and reconciliation | Calculate in integer cents, record entries in an append-only ledger and keep closed pay periods immutable. |
| AI-assisted data entry | Let a model propose an amount, verify it against the source text in code and require human confirmation. |
| Tenant isolation | Enforce access rules in the application and again in PostgreSQL with row-level security. Use passkeys and envelope encryption. |
| Architecture | Keep business domains in a modular monolith. Document the alternatives and trade-offs behind design decisions. |
| Release quality | Combine strict type checks, unit tests, database integration tests and browser tests with independent review. |
| Production operations | Deploy hardened containers, monitor the service and test encrypted backups by restoring them. |

## Tools I work with

| Area | Stack |
| --- | --- |
| Backend | Python, FastAPI, PostgreSQL, Alembic |
| Frontend | TypeScript, React, Vite, WebGL2, web accessibility and reduced-motion support |
| AI and automation | Claude API, multi-agent development, Whisper, Tesseract OCR, Telegram Bot API |
| Testing and static analysis | pytest, mypy, Vitest, Playwright, ESLint, Ruff |
| Infrastructure | Docker, Linux, Caddy, GitHub Actions |

## Open to work

I’m interested in senior full-stack and backend roles at AI startups and product teams working on financial systems, developer tools or business automation.
