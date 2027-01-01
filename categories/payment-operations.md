# Payment operations and testing

**2027-01-01 · Round 01A · Shortlist for discovery**

## Where work remains

After routine matching, an operator may still have to reconstruct a payment from order attempts, gateway records, bank entries and support correspondence. A delay, fee or reversal can look like a missing payment. The frequency and cost of this work in reachable organizations are unknown.

## Opportunity register

| ID | Problem and first buyer | Smallest credible experiment | Constraint and assessment |
|---|---|---|---|
| 001 Payment Investigator | PSP support leads need an evidence-backed timeline for conflicting debit, confirmation and reversal records. | Compare assisted investigation with manual review on closed, sanitized cases. Measure time and unsupported conclusions. | Conditional on access to representative cases. |
| 002 ReconcileAI | Finance teams investigate unmatched payments after existing rules run. | Use approved offline exports. Compare exception explanations with simple matching rules. | Keep as an add-on if human review time falls. Generic matching is crowded. |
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
