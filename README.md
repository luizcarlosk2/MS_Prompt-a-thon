# MS Prompt-a-thon 2026 — ACME Corporation

> **1st place** out of **11 teams** competing in the Prompt-a-thon at **Microsoft São Paulo, Brazil, 2026**.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A playful project built with the **Microsoft Copilot** ecosystem — **Copilot Chat**, **Microsoft 365 Copilot Premium**, **Copilot Agent Builder**, and **Copilot Cowork** — to show how RAG-powered AI agents can transform customer service.

<p align="center">
  <img src="misc/logo_acme.png" alt="ACME" height="120">
  &nbsp;&nbsp;&nbsp;
  <img src="misc/logo_professorbigorna.png" alt="Professor Bigorna" height="120">
</p>

## Team

| Member | Company |
| --- | --- |
| Luiz Carlos Franze | TIM Brasil |
| Mariane Gatto | Unilever |
| Lucas | Itaú |
| Fabio | Banco Estatal |

---

## The Scenario

**ACME Corporation** makes the famous products used by **Wile E. Coyote** in his attempts to catch the **Road Runner**. As everyone knows, in the cartoons nothing ever worked the way it was supposed to.

We started from a simple premise:

- Even with everything "going wrong," the Coyote was ACME's **best and most profitable customer**...
- ...and, by far, the **top complainer** in customer service.
- We suspected the problem wasn't the product: **he didn't read the manual**.

**What if we used AI to make this customer happy?** If he was already the most profitable customer while unhappy, imagine him satisfied.

> *"The product rarely fails. The manual is rarely read."* — ACME Knowledge Base

## The Solution: Two Agents

### Professor Bigorna — the Coyote's Tutor
*"Bigorna" is Portuguese for "anvil," so in English the name would be **Professor Anvil**, a nod to the ACME anvil that famously kept landing on the Coyote's head.*

An agent made available directly to the Coyote to answer usage questions, teaching step by step with checklists and safety warnings, and always citing the manual.

- **RAG:** Product Catalog + User Manuals
- **Prompt:** [`Prompt_Agent_ProfessorBigorna.md`](Prompt_Agent_ProfessorBigorna.md)

### ACME Customer Support — the Help Desk
A support agent that diagnoses and resolves tickets by cross-referencing batch and serial numbers against the case history.

- **RAG:** Product Catalog + User Manuals + **Knowledge Base** of resolved cases + **Produced Products List** (batches and serial numbers, with status and production incidents)
- Identifies batches that are **CONDEMNED** (recall), **under analysis**, and **released with reservations**, separating real defects from misuse.
- If a batch/serial is not on the list (which may be outdated), it proceeds with the resolution as usual — without denying service to the customer.
- **Prompt:** [`Prompt_Agent_CustomerSupport.md`](Prompt_Agent_CustomerSupport.md)

## Repository Structure

```
.
├── Prompt_Agent_ProfessorBigorna.md      # Professor Bigorna agent configuration (Agent Builder)
├── Prompt_Agent_CustomerSupport.md       # ACME Customer Support agent configuration (Agent Builder)
├── RAG_Base/
│   ├── ProductsCatalog/                  # ACME 2026 Product Catalog (10 products)
│   ├── UserManuals/                      # User Manuals (md/ and doc/)
│   ├── KnowledgeBase/                    # Knowledge Base: 10 resolved cases (2016–2025)
│   └── Dispached_products/               # Produced/shipped batches and serial numbers (.xlsx)
├── presentation/
│   └── ACME_Corporation_v12.html         # Project presentation
└── misc/                                 # ACME and Professor Bigorna logos
```

## Coyote-Friendly™ Product Line

| Model | Product |
| --- | --- |
| FUC-9000 | Ultrasonic Horse-Mounted Rocket |
| CL-42 | Lunar Catapult |
| PTB-88 | Beep-Beep Turbo Roller Skates |
| IGR-500 | Giant Reversible Magnet |
| BIA-1T | Smart Self-Positioning Anvil |
| BP2D-PRO | Portable 2D Hole |
| PDI-XL | Instant Dehydrated Boulder |
| RCS-360 | Super-Elastic Capture Net |
| JBD-XR | Desert Jet Bike XR |
| DPL-PRO | Premium Road Runner Disguise |

## How to Reproduce

1. Upload the contents of `RAG_Base/` to SharePoint/OneDrive.
2. In **Copilot Agent Builder**, create each agent using the `Prompt_Agent_*.md` files (name, description, instructions, knowledge, and conversation starters).
3. Test with the suggested conversation starters — they cover condemned, under-analysis, released-with-reservations, released, and unlisted batches.

## Disclaimer

All content is **fictional**, created exclusively for Microsoft Copilot training and demonstration purposes. It does not describe real equipment, companies, or events, and the instructions in the manuals are deliberately theatrical.

## Copyright

**Looney Tunes**, **ACME Corporation**, and the characters **Wile E. Coyote**, **Road Runner**, **Bugs Bunny**, **Daffy Duck**, **Taz (Tasmanian Devil)**, **Sylvester**, **Tweety**, and all other characters mentioned in this repository and in the presentation are trademarks and property of **© Warner Bros. Entertainment Inc.** All rights reserved.

This is an **unofficial, non-commercial** project, created as a parody and tribute for an educational exercise (Microsoft Prompt-a-thon 2026). It has no affiliation with, sponsorship from, or endorsement by Warner Bros. Discovery or any of its subsidiaries. Microsoft, Microsoft 365, and Copilot are trademarks of Microsoft Corporation.

## License

The original material in this repository — agent prompts, manuals, catalog, knowledge base, spreadsheets, and presentation — is licensed under the **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. See the [`LICENSE`](LICENSE) file.

You are free to **share** and **adapt** the material for any purpose, as long as you give **appropriate credit** to the team, provide a link to the license, and indicate if changes were made.

> The CC BY 4.0 license does **not** apply to the Warner Bros. trademarks and characters or to the Microsoft trademarks described under *Copyright* above.
