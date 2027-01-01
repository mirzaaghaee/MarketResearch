# Payment operations and testing

**2027-01-01 · Round 01A · Shortlist for discovery**

## Where work remains

After routine matching, an operator may still have to reconstruct a payment from order attempts, gateway records, bank entries and support correspondence. A delay, fee or reversal can look like a missing payment. The frequency and cost of this work in reachable organizations are unknown.

## Opportunity register

| ID | Problem and first buyer | Smallest credible experiment | Constraint and assessment |
|---|---|---|---|
| 001 Payment Investigator | PSP support leads need an evidence-backed timeline for conflicting debit, confirmation and reversal records. | Compare assisted investigation with manual review on closed, sanitized cases. Measure time and unsupported conclusions. | Conditional on access to representative cases. |
| 002 [ReconMind](#reconmind) (formerly ReconcileAI) | Finance teams investigate unmatched payments after existing rules run. | Use approved offline exports. Compare exception explanations with simple matching rules. | Keep as an add-on if human review time falls. Generic matching is crowded. |
| 003 OpsiMind Payments | Operations leads need to explain a drop in successful payments. | Replay historical incidents with the final diagnosis hidden. | [Pilot access is the main obstacle](opsimind.md). |
| 004 PayTestAI | Payment QA leads need regression coverage for retries, duplicate processing, timeouts and reversals. | Generate scenarios for a synthetic service. Compare with an existing suite using known business-rule failures. | First candidate for a low-access test. Confirm teams would pay beyond current tooling. |
| 005 PayInsight | Merchant finance leads need to explain discrepancies between orders, gateway results and deposits. | Compare three sanitized reports. Separate pending settlements, fees, refunds and unexplained differences. | Retain if transaction volume justifies a subscription. A failed attempt is not automatically lost revenue. |

## Evidence and competition

- [End Close, YC W26](https://www.ycombinator.com/companies/end-close) targets payment exception investigation. [Clerked, F25](https://www.ycombinator.com/companies/clerked) addresses payables. [Rex, S26](https://www.ycombinator.com/companies/rex-inc) handles order-to-cash work including disputes and allocating receipts. These are product signals. Iranian willingness to pay remains unknown.
- [Mabna, catalog p. 15](https://mabna.ir/images/mabna/catalouge/introduction.pdf#page=15) describes reconciliation across transaction networks. [Yeksa](https://yeksa.io/solutions/finance/bank-reconciliation) advertises AI-assisted bank matching and suggested corrections. [Raz System](https://razsystem.com/payment-gateway-accounting-shaparak-razsystem/) describes gateway accounting and [Finaivo](https://www.finaivo.com/insights/payment-gateway-payout-reconciliation) explains the three-report workflow.
- The strongest incumbent may be internal scripts, existing QA suites or a spreadsheet. Independent growth, retention and pricing evidence for comparable local products still needs investigation.

## Commercial test

A team license for testing or a merchant subscription for analytics could work if benefits exceed integration, review and support costs. Keep monetary calculations deterministic. Require source evidence for financial status and leave unresolved cases open. Start read-only, with no transfers or ledger changes.

Ask a QA lead to show a recurring failure that escaped the current suite, using a synthetic reconstruction. Ask a finance operator to describe the last exception that took senior staff time. Prioritize the workflow with an accessible evaluator, repeat volume and a budget owner. Stop if rules perform equally well or review consumes the savings.

## 2027-01-01 follow-up — Reported non-receipt after a successful transfer

**Evidence level: one informal industry conversation.** A practitioner independently raised reconciliation as a leading operational pain. In the example, the sending side saw success, the recipient reportedly lacked the credit and resolution required direct coordination with another institution. No transaction records were reviewed. Frequency, cause distribution, buyer demand and repeatability remain unknown.

**Refinement of 001 and 002.** Matching internal records may reveal no discrepancy. A customer report opens an investigation. Separate evidence gathering, counterparty response and confirmation of the final outcome. [End Close](https://www.ycombinator.com/companies/end-close) addresses reconciliation exceptions. [Swift Case Management](https://www.swift.com/products/case-management) illustrates structured interbank investigations in a different network. Neither establishes local coverage or willingness to pay.

**Scalability test.** Ask two independent institutions to walk through recent cases without sharing private records. Separate active staff minutes from elapsed time waiting for another organization. Compare the evidence checklist, timeline, ownership, escalation deadlines and closure criteria. Bank-specific data mappings and contact procedures may vary. Test whether the same workflow works with configuration alone.

**Smallest experiment.** Compare the current process, a structured checklist and AI-assisted case preparation on authorized, sanitized closed cases with outcomes hidden. Count active minutes, repeat contacts, missed evidence and unsupported closure recommendations. Keep outreach and closure human-controlled. If delays come mainly from unavailable counterparty evidence or bespoke negotiation, a single-bank assistant may save little. Reconsider a standalone product unless a second buyer can gain measurable value independently.

## 2027-01-01 follow-up — Rare exceptions and incident spikes

**Practitioner assessment, unquantified.** Existing rules reportedly handle most routine reconciliation at many banks and payment providers. Residual exceptions are usually rare but rise during incidents. This is a domain observation, not a market survey. The number of cases, incident frequency and amount of repeated labor remain unknown.

**Research decision.** Lower the priority of standalone reconciliation automation. Investigate the intersection of 001, 002 and [003](opsimind.md). A spike in complaints may represent one shared incident or many unrelated problems. Check how teams already group cases and whether they still repeat evidence gathering or counterparty follow-up. Keep individual outcomes open until verified.

**Test before building.** Reconstruct one resolved incident using aggregate counts. Separate affected transfers, complaints, distinct investigations, external contacts, active staff hours and elapsed waiting time. Compare current handling with simple grouping by time, destination and status. Test AI only for residual work such as interpreting inconsistent case notes. Measure missed cases, incorrect grouping and net staff minutes saved after review. Repeat with a second provider. If one call already handles most cases or external waiting dominates, park the standalone product. Estimate annual value from actual incident frequency and avoid extrapolating peak demand to ordinary days.

## ReconMind

**2027-01-01 · IDEA-002 · Active research candidate.** ReconMind carries forward ReconcileAI with a narrower focus on exceptions left after routine matching. It draws on payment investigation (001) and outcome assurance (011). The decision to build it or combine it with [OpsiMind](opsimind.md) remains open.

**Core question:** When service recovers, which transfers still need attention, who owns the next step and what evidence confirms the customer outcome?

| Product option | Buyer and scope | Evidence that would favor it |
|---|---|---|
| Standalone ReconMind | Payment operations teams use existing exception reports, transaction histories and complaints to group cases, assemble evidence and track unresolved transfers. | Two institutions can use the same workflow without observability integrations, and a buyer values the time saved after human review. |
| ReconMind within OpsiMind | Incident teams supply affected services, time windows and suspected causes. ReconMind links candidate transactions, groups related exceptions and reports remaining customer impact after service recovery. | Incident context finds additional affected cases or reduces investigation time enough to justify integration. A buyer owns the combined outcome. |

**Next test.** Replay the same authorized, sanitized incident in three passes: existing rules and operator workflow, ReconMind using payment records alone, then ReconMind with OpsiMind-style incident context. Compare missed cases, incorrect grouping, active staff minutes, external waiting time and unsupported closure recommendations. Keep outcomes unverified until evidence arrives. No automated money movement or case closure.

If a simple query performs equally well, or counterparty delay accounts for nearly all the cost, park the AI product. Check annual incident frequency and per-bank integration effort before extrapolating savings.
