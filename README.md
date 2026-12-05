# Skills Portal · working tools for payments BAs, POs & PMs

**Twenty tools that do the job of a Business Analyst, Product Owner or Product Manager in card payments: test an API, run SQL, draw a BPMN, plan a PI, run a UAT, tokenise a card, follow a chargeback. Each one needs 3–4 inputs and about 60 seconds, works without AI, and Claude drafts, critiques and explains on top. English samples follow Visa rules (Harbor Bank); French samples follow CB rules (Banque Lumière).**

[![Open the live demo](https://img.shields.io/badge/%E2%96%B6%20Open%20the%20live%20demo-2563eb?style=for-the-badge)](https://mohoss1985-tech.github.io/AI-skills/)
[![V2](https://img.shields.io/badge/V2%20(frozen)-gray?style=for-the-badge)](https://mohoss1985-tech.github.io/AI-skills/v2/)
[![V1](https://img.shields.io/badge/V1%20(frozen)-gray?style=for-the-badge)](https://mohoss1985-tech.github.io/AI-skills/v1/)

🇫🇷 [Version française](README.fr.md) · 📖 [User manual](MANUAL.md) · [Changelog](CHANGELOG.md)

![API tester](screenshots/v2/final/api-tester-en-light.png)

## Why this project exists

**A real conversation.** A recruiter hiring for an AI builder role told the author something that changed how the author sees the job. With AI, delivery is no longer the problem: AI can build. What matters now is everything before and around the build:

- deciding what to build
- making the decisions
- understanding the market
- telling the product's story, like a product marketing manager

**That is the work the author has done all along.** The author co-founded a marketplace and fintech startup and ran its product as Product Manager / Owner for four years, held several entrepreneurship roles, and coached startup founders. Today the author works as a Business Analyst and Product Owner in card payments, aiming at AI product management. These are the skills the author brings to it.

**What the author had to work with:** the author's real day-to-day work in card payments. The loop is always the same: workshop, spec, API test, planning, UAT, impact analysis. And it gets done three times: you do it in a tool, you document it, then you automate it.

**How the author approached it, as a product manager.** In the author's AI projects, discovery starts from real-life inputs, not from the tool.

1. **Discovery:** the author listed the deliverables a BA, a PO and a PM produce every week in payments, and what each one needs as input.
2. **Definition of done:**
   - each tool takes 3 or 4 inputs and gives a result in about 60 seconds
   - each tool works without AI
   - Claude drafts, critiques and explains on top
3. **Build with AI:** Claude Code builds the tools. The author decides what each one is for and what a good result looks like.
4. **Test with real use:**
   - V1 described the skills
   - V2 made them work
   - V3 tested and fixed all 20 tools, with guided demos

**The result:** a portfolio that shows the product side of AI work: what to build, for whom and why, not only that it can be built.

## Try it in 60 seconds

| Demo | What you see |
|---|---|
| [**Test a card-blocking API**](https://mohoss1985-tech.github.io/AI-skills/#/tool/api-tester?sample=en:0) | Method + URL, auth, data, expected result. Send → 200, click a value to make a check, then pay with the blocked card → declined 41. Export curl, Postman, pytest. |
| [**Notes → user stories → Jira**](https://mohoss1985-tech.github.io/AI-skills/#/tool/story-builder?sample=en:0) | Example mapping turns rules into stories and Gherkin, with an INVEST check per story and a Jira CSV. |
| [**Top decline codes with SQL**](https://mohoss1985-tech.github.io/AI-skills/#/tool/sql-runner?sample=en:0) | Real SQL on a sample card database, right in the browser. One query finds the stolen card approved in stand-in. |

## Use it for real

The live demo is for trying the tools. To use them on **your own projects, data and APIs**, run Skills Portal on your
computer — only Python 3 is needed:

1. Click the green **Code** button on this page → **Download ZIP**, and unzip it (or `git clone` this repo).
2. Open a terminal in that folder and run `python3 app/server/server.py`
3. Open **http://localhost:4317**. Your work is saved in `app/data/kit.db`, and the API tester can call **any API you can reach** (internal, VPN, UAT), through your company proxy if needed.

📖 **[User manual](MANUAL.md)**: install on Mac / Windows / Linux, how every tool works, and a section per tool (what you bring, the steps, the files you get, limits). Every tool page also links to its section.

## V2 → V3 (Skills Portal, Nov 16)

V2 is frozen at [/v2/](https://mohoss1985-tech.github.io/AI-skills/v2/) and V1 at [/v1/](https://mohoss1985-tech.github.io/AI-skills/v1/).
Every V2 tool was used for real in a browser, scored and fixed (audit: `research/v3/`).

| | V2 | V3 (Skills Portal) |
|---|---|---|
| Tools broken / weak | 2 / 13 | 0 / 0 known bugs |
| Talking points | none | every tool: *Replaces …*, what it does, how it works (EN + FR) |
| Demo | samples opened already computed | guided: the sample fills the inputs, **you** press Run (⌘↵) |
| AI risk register | could say "Minimal" for credit scoring | EU AI Act decision tree with article numbers and current dates |
| RAG eval | word matching | claim-level checks (polarity, units, hallucinations) + LLM-judge prompt |
| Tokenization | end state only | step-by-step sequence (Next ▸) + token lifecycle |
| Jira / Xray exports | epic link lost; Cucumber dropped | epic linked by ID; Manual + Cucumber + Generic; SFD rules import into UAT and Xray |

## V1 → V2

| | V1 (Nov 2, [frozen at /v1/](https://mohoss1985-tech.github.io/AI-skills/v1/)) | V2 |
|---|---|---|
| What a skill gives you | A document written by Claude from a form | A working tool + the document |
| API testing | A test plan to read | A real API client: 4 inputs, no-code checks, curl / Postman / pytest export |
| SQL | A query to copy | Runs on a sample card database, locally and in the browser |
| Process maps | Generated `.bpmn` | Editable BPMN canvas (bpmn-js) |
| Backlog, UAT, RAG eval | Reports | Live WSJF grid, go/no-go gauge, release gate |
| Payments depth | Authorisation, card blocking, chargebacks | + **Tokenisation simulator** (card → Apple Pay token) and **payment lifecycle & chargeback simulator** |
| Design | Single column | Design system, light/dark, ⌘K, EN/FR |
| Security | Local server | + Origin/Host checks and a per-boot write token |

## The twenty tools

| Group | Tools |
|---|---|
| Specify | BPMN editor · PRD builder (goal → requirement → metric trace) · Story builder · SFD builder |
| Test | API tester · UAT tracker · Xray builder |
| Data | SQL runner · Mapping grid · Tokenisation simulator · Payment lifecycle & chargebacks |
| Plan | WSJF & PI planner · Impact heatmap |
| Facilitate | Workshop kit (agenda, timer, notes → report) · RACI & power grid · Journey builder |
| AI governance | AI risk register (EU AI Act) · RAG eval scorer · KB audit · AI use-case scorer |

```bash
python3 app/server/server.py      # then open http://localhost:4317 (no installs, no API key)
```

---

The author works in card payment networks. The work sits between **issuers** (émetteurs), **acquirers** (acquéreurs) and the network: card **authorisation**, **PAN declaration** (blocking a lost or stolen card, declaring fraud), **chargebacks** (impayés), interchange, clearing and settlement, and the APIs between them.

The work is always the same loop: run a workshop, write the spec, test the API, plan the release, run the UAT, measure the impact of the next rule change. Each time it happens three times: **do it** in a tool, **document** it, then **automate** it for next time.

This repository does it once. Each skill holds the method (SFD structure, WSJF, exit criteria, data quality dimensions, BPMN, Gherkin…). The app turns it into a guided form: answer a few short questions, drop your documents, and Claude produces the deliverable plus the files your tools import (Jira CSV, Xray, SQL, `.bpmn`, pytest).

---

## Three use cases, two schemes

| Use case | English samples: **Visa** (Harbor Bank, an issuer) | French samples: **CB** (Banque Lumière, émetteur CB) |
|---|---|---|
| **Authorisation** | VisaNet, issuer decision, **Stand-In Processing**, Exception File, response codes (00, 51, 54, 41, 43, 59, 1A) | Network CB, issuer authorisation server, fallback processing, CB2A response codes (00, 51, 54, 41, 43, 59, 91) |
| **PAN declaration** | Block a lost / stolen card, list the PAN on the **Visa Exception File**, suspend wallet tokens, **report the fraud to Visa** | **Mise en opposition**, unauthorised transactions refunded by the end of the next business day (CMF art. L133-18), **déclaration de fraude au GIE CB** |
| **Chargebacks** | **Visa dispute conditions** (10 fraud, 11 authorisation, 12 processing errors, 13 consumer disputes), fraud reported before a fraud dispute | **Impayés CB**, cardholder contestation within 13 months (CMF art. L133-24), fraud declared before the impayé |

```mermaid
flowchart LR
  C([Cardholder]) -- card --> M[Merchant]
  M -- "authorisation request" --> A[Acquirer]
  A --> N{{Visa / CB network}}
  N --> I[Issuer]
  I -- "00 approved / decline code" --> N
  N -. "issuer down: stand-in" .-> N
  C -- "PAN declaration: lost, stolen, fraud" --> I
  I -- "fraud report · chargeback" --> N
  N -- "chargeback" --> A
```

The English samples use **Visa** terms and the French samples use **CB** terms. The interface shows the samples of its language. Scheme figures that only the scheme rulebook can confirm (fraud type codes, reporting deadlines, CB reason codes) are marked *to confirm* in the samples.

## The project behind the samples: declaring a lost or stolen card

| Step | Skill | English (Visa) | French (CB) |
|---|---|---|---|
| Frame | PRD | [Declare a lost or stolen card in the app](app/server/seed/3-prd.md) | [Mise en opposition dans l'appli](app/server/seed/103-prd.md) |
| Workshop | Workshop & report | [Notes → report](app/server/seed/16-workshop.md) | [Notes → compte-rendu](app/server/seed/116-workshop.md) |
| Specify | Functional spec (SFD) | [Block, Exception File, fraud report](app/server/seed/17-sfd.md) | [Opposition, remboursement, déclaration](app/server/seed/117-sfd.md) |
| Stories | User stories | [Block a card, flag unknown payments](app/server/seed/5-stories.md) | [Opposition et contestation](app/server/seed/105-stories.md) |
| Plan | Backlog & PI planning | [WSJF, PI objectives, Jira CSV](app/server/seed/21-backlog.md) | [WSJF, objectifs de PI](app/server/seed/121-backlog.md) |
| Test | UAT campaign | [Day 8 dashboard](app/server/seed/18-uat.md) | [Recette J8](app/server/seed/118-uat.md) |
| Report fraud | Data mapping | [Fraud cases → Visa fraud reports](app/server/seed/20-mapping.md) | [Dossiers → déclarations GIE CB](app/server/seed/120-mapping.md) |

And around it:

| Work | Skill | English (Visa) | French (CB) |
|---|---|---|---|
| Authorisation flow | Process map | [Visa authorisation with stand-in](app/server/seed/1-process.md) (BPMN) | [Autorisation CB avec secours](app/server/seed/101-process.md) (BPMN) |
| Authorisation analytics | SQL query | [Approval rate and top decline codes](app/server/seed/4-sql.md) | [Taux d'acceptation et codes de refus](app/server/seed/104-sql.md) |
| Chargebacks API | API test plan | [Disputes API (Visa conditions)](app/server/seed/2-api.md) | [API impayés](app/server/seed/102-api.md) |
| Chargebacks process | Gap & impact analysis | [Chargebacks out of spreadsheets](app/server/seed/19-impact.md) | [Contestations et impayés hors Excel](app/server/seed/119-impact.md) |

The figures come from the skills' scripts ([`uat_report.py`](skills/running-uat/scripts/uat_report.py), [`wsjf.py`](skills/managing-backlog/scripts/wsjf.py), [`check_mapping.py`](skills/mapping-data/scripts/check_mapping.py), [`build_bpmn.py`](skills/modeling-processes/scripts/build_bpmn.py)), and the SQL was run on test data.

## How a deliverable is made

1. **Pick a deliverable** (grouped by phase: frame, specify, plan / test / deliver, conversational AI).
2. **Answer the quick questions:** 3 to 6 short, precise inputs per skill. Examples: which scheme rules, which phase of the UAT, which flow type for a mapping. Required ones are marked *.
3. **Drop your documents:** PDF, Word, Excel, PowerPoint, CSV, PNG or JPEG. They are the **privileged source**: Claude reads them first, bases facts and figures on them, names the file each one comes from, and flags where your notes disagree with them. Word, Excel and PowerPoint text is extracted locally.
4. **Add skill knowledge once:** on each skill page, documents reused by every deliverable of that type (scheme rulebook, internal procedures, templates).
5. **Get the deliverable**, discuss it in the conversation next to it, add a newer document later to update it, export to Word or PDF.

## The skills

### Discover & frame
| Skill | You get |
|---|---|
| [**Workshop & report**](skills/facilitating-workshops/SKILL.md) | Workshop plan, or a report with decisions, numbered requirements, business rules, open questions and actions |
| [**Gap & impact analysis**](skills/analysing-gaps-and-impacts/SKILL.md) | Existing vs target, regulatory traceability, impact matrix with sizes and owners, transition plan |
| [**Process map**](skills/modeling-processes/SKILL.md) | Colour-coded BPMN 2.0 with swimlanes, steps traced to the source, open questions |
| [**PRD**](skills/writing-prds/SKILL.md) | One-pager or full PRD with evidence, goals, guardrail metrics, traceable requirements |

### Specify & build
| Skill | You get |
|---|---|
| [**Functional spec (SFG / SFD)**](skills/writing-functional-specs/SKILL.md) | Business rules, screens, messages, interfaces, NFRs, traceability, test ideas; or a review of a spec |
| [**User stories**](skills/writing-user-stories/SKILL.md) | Sprint-ready stories, Gherkin (English or French keywords), INVEST check |
| [**API test plan**](skills/testing-apis/SKILL.md) | Test matrix tied to business rules, runnable pytest, reference docs |
| [**Data mapping**](skills/mapping-data/SKILL.md) | Data dictionary, mapping, code tables, data quality rules, reconciliation SQL |
| [**SQL query**](skills/generating-sql/SKILL.md) | Readable SQL, plain-language walkthrough, validation queries |

### Plan, test & deliver
| Skill | You get |
|---|---|
| [**Backlog & PI planning**](skills/managing-backlog/SKILL.md) | WSJF ranking, a plan that fits the capacity (dependencies pulled forward), PI objectives, ROAM, Jira CSV |
| [**UAT campaign**](skills/running-uat/SKILL.md) | Strategy, exit criteria, daily dashboard from Jira / Xray / Squash / HP ALM exports, triage, go / no-go, sign-off |
| [**Xray tests**](skills/managing-xray-tests/SKILL.md) | Manual, Cucumber and Generic tests with coverage, import files for Xray Cloud and Server / Data Center |
| [**Steering & alignment**](skills/aligning-stakeholders/SKILL.md) | Decision memo, steering update, RACI, release notes, change plan |

### Conversational AI & RAG
[AI use-case roadmap](skills/prioritizing-ai-use-cases/SKILL.md) · [Conversation design](skills/designing-conversational-journeys/SKILL.md) · [RAG evaluation](skills/evaluating-rag-quality/SKILL.md) · [AI risk & guardrails](skills/governing-ai-risk/SKILL.md) · [Knowledge base curation](skills/curating-knowledge-bases/SKILL.md), with a [banking assistant case study](examples/banking-ai-support/README.md).

## Skills Portal: the app

```bash
python3 app/server/server.py      # then open http://localhost:4317
```

- **Quick questions and documents** on every deliverable, plus a reusable **knowledge** folder per skill.
- **English and French:** the **FR / EN** switch translates the interface, the questions and the Guide, and shows the Visa or CB samples and scenarios.
- **A finished sample and two scenarios per skill**, in each language.
- **Files your tools import**, each with Copy and Download.
- **Guide and Xray assistant:** instant answers on the skills, the jargon (stand-in, Exception File, opposition, response codes, WSJF…) and the app.
- **No API key:** requests wait in a local queue; Claude, in a Claude Code session, picks them up with [`app/server/kit.py`](app/server/kit.py), which lists the answers and the documents to read first.



## Repository layout

```
skills/     twenty skills, one SKILL.md each (+ scripts/, templates/, examples/)
app/        server/ (server.py, kit.py, catalog.py, db.py, router.py, routes/, tools/, seed/ samples: 1–21 English,
            101–121 French), web/ (index.html, css/, js/ ES modules, js/tools/<id>/), data/ (local database, not in git)
examples/   conversational AI case study
market/     freelance market analysis and method
```

## More from the author's AI portfolio

| Project | What it is |
|---|---|
| [**Fitbit Air on Steroids (MRH1)**](https://github.com/mohoss1985-tech/fitbit-air-on-steroids) · [live demo](https://mohoss1985-tech.github.io/fitbit-air-on-steroids/demo/) | A custom iOS app (SwiftUI + HealthKit) for the Google Fitbit Air: Whoop-style scores, lab-style body panels and every health metric explained. Built with Claude. |

All organisations, cards and figures are fictional (test card numbers only). Not affiliated with Visa or GIE CB. Code: MIT · samples, docs and screenshots: CC BY 4.0.

All organisations and figures are fictional. Scheme rules are paraphrased for the samples; confirm codes and deadlines against the current Visa Core Rules or CB rules, and legal points with your legal and compliance teams.
