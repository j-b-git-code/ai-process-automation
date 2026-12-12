# AI Process Automation

**Find the broken process, measure it, then automate it with the right level of AI.**

This is the full arc of putting AI to work on real business processes: discovering how a process actually runs, mining event data to see where it breaks, automating the repetitive parts in code, and handing judgment-heavy document work to AI agents with guardrails. It's the same sequence I'd run with a customer in a forward-deployed or solutions engagement, and the same one I use inside my own Sales Engineering org.

> From the Business Process Automation with AI course in my M.S. in Data, Analytics and Insights at UW-Madison. All company names, people and records are fictional or synthetic course scenarios.

| Stage | What I built | Folder |
|---|---|---|
| Discover | Process map and stakeholder review for a SaaS customer onboarding flow | [`01-process-discovery`](01-process-discovery) |
| Measure | Process mining on 22,625 insurance claims and a loan application log | [`02-process-mining`](02-process-mining) |
| Automate | One-click Python pipeline that turns a raw CRM opportunity export into a QBR-ready report | [`03-qbr-pipeline-automation`](03-qbr-pipeline-automation) |
| Augment | AI agent workflows that draft evidence-based asset and renewal briefings from messy files and email | [`04-agentic-document-workflows`](04-agentic-document-workflows) |
| Build | Coding-agent project: finding and fixing flaws in a fraud risk-scoring codebase with Claude Code, backed by tests | [fraud-detection](https://github.com/j-b-git-code/fraud-detection) |

---

## 1. Discover: why new SaaS customers churn in their first 30 days

A fictional work-management SaaS company was losing a large share of new customers within 30 days. Working only from seven scattered internal artifacts (a welcome email, a kickoff call transcript, a support chat, team Slack, a customer survey and a handwritten note about imports), I mapped the onboarding process across six swim lanes and built a stakeholder review to validate it.

What the map surfaced:
- **Three teams were chasing three different goals.** Growth wanted invites in week one, Success wanted a board plus 5 active users in two weeks, and Product thought asking for the whole team on day one was too pushy.
- **42%** of users stopped at the Invite Team page right after email verification.
- One customer failed an upload **3 times** before anyone told him about an unpublished 100-row import limit.
- A **48-hour** wait for IT approval on the Salesforce integration was mentioned nowhere in the setup guide.
- **Nobody owned** follow-up when a customer missed the 14-day activation milestone.

The review proposes quick wins (a "skip for now" option, one published import rule, an integration prerequisites checklist) and bigger projects (a background importer with row-level errors, starter templates, day-7 and day-14 activation tracking). It ends with the decisions the room has to make, starting with who owns onboarding end to end.

![Onboarding process map](01-process-discovery/onboarding_process_map.png)

## 2. Measure: process mining on insurance claims

Using Python process mining, I reconstructed the actual path of every claim from first notice of loss to close, then looked for variants, rework and delays.

- **The process is very standard.** Two paths cover 97.8% of claims, and the other 15 variants account for just 2.2%.
- **The biggest delay is at the very start.** First notice to claim assignment averages about **15 days**, three times longer than any other step. Faster assignment would shorten every single claim, so that's the clearest improvement target.
- **About 1 in 5 claims closes with no payment**, and nothing in the data explains why. Payment rates are flat across accident type and car make, and claim amounts are the same for paid and unpaid claims. That's a question for the claims team, not the model.
- **A few out-of-order cases need a look:** 106 claims show a payment sent *after* the claim was closed.

![Directly-follows graph of the claims process](02-process-mining/insurance_claims_directly_follows_graph.png)

## 3. Automate: the quarterly business review pipeline

Before every QBR, someone has to turn a raw CRM opportunity export into a clean report: drop unused columns, scrub data, sort by forecast category, and rebuild the same charts. This notebook does it in one run:

- All the settings that change from quarter to quarter live in one cell
- The output file is named for the current fiscal quarter automatically (July fiscal-year start)
- Rows are sorted by forecast category (Closed Won through Prospect), then by ACV within each category
- Charts are built for ACV and deal count by bucket (closed, advanced pipeline, pipeline), deals by SE stage, and top opportunity owners and SEs by ACV, with SE credit split correctly across multi-SE deals
- **The saved file is read back and validated against the requirements**, so what's checked is what's actually on disk

This is a report SE leaders, me included, rebuild every quarter. It runs on a fully synthetic dataset modeled on a real CRM export schema, with no production data. See [`SYNTHETIC_DATA.md`](03-qbr-pipeline-automation/SYNTHETIC_DATA.md).

## 4. Augment: agentic document workflows

Two scenarios where an AI agent has to read a messy pile of real-world inputs (rent rolls, inspection reports, loss runs, email threads, call transcripts, site photos, half-finished spreadsheets) and produce a decision-ready briefing for a professional.

**The interesting part is the progression.** The [prompt sequence](04-agentic-document-workflows/renewal-readiness/prompts.md) starts with a one-line request and adds structure, then new data sources, then a reusable skill with a required template, then concise and detailed versions for different audiences. Each step measurably changed the output.

**Guardrails built into the workflow:**
- Use only the provided sources, and never invent lease, policy, claim or financial facts
- Tag every claim as **[C]** confirmed in a source, **[I]** inferred concern, or **[Calc]** calculated
- Flag anything that needs human or licensed review, and make no legal or coverage determinations
- Fill the organization's required template instead of inventing a new format

Sample outputs:
- [Quarterly asset review](04-agentic-document-workflows/asset-review/output_quarterly_asset_review.md) for a commercial property. It found that about 49% of occupied space rolls within 12 months, the two chronically late tenants have no renewal options, and one "stable" tenant is quietly questioning whether to stay.
- [Renewal readiness briefing](04-agentic-document-workflows/renewal-readiness/output_renewal_readiness_concise.md) for a manufacturing client's insurance renewal. It found that one open forklift claim accounts for 52% of all incurred losses, and that exposure growth (a second shift, a new warehouse, new vehicles) isn't yet reflected in the submission.

This is the pattern I believe in for enterprise AI: the agent does the reading and drafting, every claim is traceable to a source, and a human owns the decision.

**Stack:** Python, pandas, PM4Py, matplotlib, Google Colab, Lucid, AI agents with skills and templates, Claude Code
