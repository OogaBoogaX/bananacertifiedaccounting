# Banana Certified Accounting 🍌🦍

Count bananas. Keep receipts. Build in public.

Team Ooga Booga uses Banana Certified Accounting (B.C.A.) to document project costs, funding proposals and plans for public financial reports.

“Banana Certified” is our project name. We claim no professional accounting certification. These documents do not constitute audited financial statements.

## Feed the Oogas

Community contributions help Team Ooga Booga build free and open-source software and teach others how to contribute. [Our plan for new contributions](funding/feed-the-oogas.md) explains how the team intends to hold bitcoin for documented project expenses, what can appear publicly and how to read the banana display.

## Accounting review · December 30, 2026

We're reviewing how to track funds and expenses separately for Ooga Booga Land and other community projects. Each financial update should name the project, identify who received the funds, cover a specific period and explain what has been reconciled.

**Before paying**, check who will receive the payment and what it will support. This repository provides no payment instructions. We do not currently represent contributions as tax-deductible.

The [October funding plan](funding/README.md#priorities-recorded-october-17-2026) and [budget estimate](finance/budget.md) are historical. The [November banana pile decisions](funding/README.md#ooga-booga-land-display-decisions) explain how the game should count funds. Neither the display nor the payment feed establishes a reconciled balance here.

## Start here

| Document | What it covers |
| --- | --- |
| [Decision log](governance/decisions.md) | Dated decisions, their scope and supporting evidence |
| [Monthly report template](templates/monthly-report.md) | Reconcile funds by project and recipient, then publish a summary |
| [Expense policy](governance/expense-policy.md) | Proposed rules for approval, reimbursement, custody and conflicts |
| [AI cost worksheet](templates/ai-cost-worksheet.md) | Blank worksheet for private use. Publish only category summaries. |

## Research and earlier proposals

| Document | What to check before use |
| --- | --- |
| [Funding options](funding/README.md) and [budget](finance/budget.md) | Recheck the October assumptions, fees, recipient and project costs. |
| [SPI fit check](funding/spi/fit-check.md) and [inquiry draft](funding/spi/initial-inquiry.md) | Outreach and applications remain deferred. The draft is unsent. |
| [Project history](funding/project-history.md) | Dated public evidence of project activity and contributions. |
| [Licensing brief](governance/licensing.md) | Earlier options for discussion. The [license](LICENSE) remains unchanged. |
| [Software brief](software/README.md) | Proposal for general-purpose open-source accounting tools. No application is included here. |
| [Organization profile](organization/README.md) | Proposed wording and a separate review process for publishing it. |

## October 17, 2026 snapshot

The team described how volunteers built in public and helped others learn to contribute. Its initial funding goal was to cover project expenses, mainly AI development tools. This table describes what the repository recorded at that time.

| Question | October record |
| --- | --- |
| Funding and sponsorship | No commitments or fiscal sponsor recorded. The team deferred the SPI inquiry and application. No tax-deductible giving arrangement was confirmed. |
| Bitcoin and AI costs | The team reported a Lightning node launch and prioritized preparing for bitcoin donations and reducing AI costs. Holding a treasury in bitcoin was an intention. |
| Budget and expense policy | The estimate was unitemized. Neither the budget nor the expense policy had been approved. |
| Financial reports | No report or reconciled balance was published. [Earlier test payments](funding/README.md#existing-donation-features) needed private reconciliation. |
| Software | A general-purpose accounting application was proposed. |

## Status labels

We use these words consistently, so a reader can tell a plan from a fact.

- **Estimate:** a planning figure with a stated basis. It may use historical records, but is not an actual transaction for the forecast period.
- **Actual:** a historical amount supported by records, labeled with its period and what it measures. **Actual invoiced/incurred** is distinct from **Actual paid**; an invoice alone does not prove payment. Paid amounts require payment evidence and reconciliation.
- **Draft / Proposed:** written for discussion. It has no effect until adopted.
- **Planned:** intended future work; it does not assert that software or a service exists.
- **Deferred:** deliberately set aside; reconsideration requires a new decision, and does not authorize contact or action.
- **Approved / Adopted:** decided, with the date and evidence in the [decision log](governance/decisions.md).
- **Potential:** a funding route being explored. Nothing has been promised.
- **Committed:** a written agreement, award, or pledge exists. **Received** means the money has actually arrived.
- **Not sent / Sent:** for outgoing messages. Sending requires a team decision.

## Which document wins

Check the source for the question at hand when two documents disagree.

- The [budget](finance/budget.md) records the basis and limits of the October estimate.
- The [decision log](governance/decisions.md) records approvals. Check for outside agreements and obligations if the records are incomplete.
- The [funding history](funding/README.md) dates the options considered and links to the decisions behind them.
- Check SPI's own pages for its terms. The [fit check](funding/spi/fit-check.md) records what they said and when.
- Consult the sponsor's records for any funds it holds.
- The [published organization profile](https://github.com/OogaBoogaX/.github/blob/rock/profile/README.md) lives in `OogaBoogaX/.github`. The [draft here](organization/profile-README.md) may differ.

## Repository map

- `funding/` holds dated funding research, sponsor materials and accounting history.
- `finance/` holds the October estimate and proposed cost allocation methods.
- `governance/` contains the expense policy, licensing brief and decision log.
- `templates/` contains the public report and private cost worksheet templates.
- `software/` contains the proposed accounting software brief.
- `organization/` contains draft profile wording.
- Create `reports/` when publishing the first monthly report.
- `prompts/`: handoff instructions, not accounting records or standing authorization. **Proposed:** retain the sanitized B.C.A. review handoff here; have the team move the cave prompt to the application repository when authorized. Until then its local copy remains here. No cross-repository move was made.

## How we use this repository

- Label estimates, actual transactions, proposals, and approved decisions clearly.
- Discuss changes to plans and policies in pull requests.
- Record approvals in the [decision log](governance/decisions.md), with the date and evidence.
- Publish useful summaries. Keep original invoices, tax forms, donor identities, bank and wallet details, and account credentials in restricted storage outside this public repository. The [`.gitignore`](.gitignore) helps, but it is not access control, so review every change before publishing.

## License

The [Ooga Booga License](LICENSE) remains in place. Its wording expresses our broad reuse intent. It is a custom license, not a standard one, and these records do not claim it is legally equivalent to the Unlicense or to any other license. The [October licensing brief](governance/licensing.md) explains funder requirements and options. No license change has been adopted.

[GitHub organization](https://github.com/OogaBoogaX) · [Homepage](https://oogabooga.rocks)
