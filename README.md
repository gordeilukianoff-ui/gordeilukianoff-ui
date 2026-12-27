<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.png">
  <img src="banner-light.png" alt="Gordei Lukianoff, signed in points of light. The line under the name is 381 dots, one for every change merged into Pact from 14 to 27 December 2026.">
</picture>

### Money has no time for “roughly”.

So I made **[Pact](https://pact.software)**, the software a webcam studio runs on. The money of one night belongs to five: the model, the operator, the trainer, the manager, the studio. Open any number in Pact and it explains itself.

I'm Gordei Lukianoff, a developer from Ukraine. I don't type the code by hand. **I decide what the system is and what it must never do. AI agents write it. Tests decide whether it stays.**

### The first two weeks, counted

| 14 to 27 December 2026 | |
|---|---:|
| Changes merged | 381 |
| Automated tests | 2,600+ |
| Lines of application code | about 140,000 |
| Architecture decisions, written down with the reason | about 300 |
| Languages the product speaks | 5 |

The dotted line under my name is those 381 changes, one dot each.

### What Pact refuses to get wrong

- **Money.** Whole cents only, never floating point. The ledger only grows. A closed period never changes: a correction goes into an open one and points back.
- **Walls between studios.** The application checks them, PostgreSQL row-level security checks a studio's books again, and tests try to climb over.
- **AI on a leash.** A model may read a report and propose a number. Code checks that the number is really in the words, and a person confirms it. No model ever decides an amount, a permission or a message that leaves the system.

### How one person keeps many agents honest

1. The rules are written before the code, and every agent reads them first.
2. Agents propose, code decides.
3. Nothing is done until its tests pass, and no test is ever switched off to get there.
4. Agents that did not build a thing are sent to break it.
5. Every decision is kept in writing, so the next agent argues with the reason and not with a guess.

### What it runs on

Python, FastAPI, PostgreSQL, TypeScript, React, Docker, a Telegram bot, and a first page drawn in raw WebGL2 without a library.

The repository is private. The product is at **[pact.software](https://pact.software)**, I am at **[glukianoff@pm.me](mailto:glukianoff@pm.me)** and on **[Instagram](https://www.instagram.com/gordeilukianoff/)**.
