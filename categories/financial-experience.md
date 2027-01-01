# Banking experience and agent payments

**2027-01-01 · Round 01B · Deprioritize autonomous execution for a first startup**

## Customer problem

A customer wants an obligation fulfilled. A receipt alone may leave them wondering whether a bill was cleared, a ticket issued or a refund credited. The opportunity is to connect the request, approval, payment, settlement and final outcome across systems.

## Evidence

- [Jota](https://jota.ai/) supports conversational payments in Brazil. [Exame, October 2026](https://exame.com/bussola/chatbot-revela-como-o-brasileiro-fala-sobre-dinheiro/) reported nearly 400,000 customers and R$560 million in monthly processed volume. This does not tell us active retention, profitability or whether the model transfers from Pix to Iran.
- [Bank Pasargad](https://t.me/s/bankpasargadtelegram) announced Wepod’s Pada conversational assistant. Its end-to-end transaction coverage was not independently tested.
- [Stripe Treasury, November 2026](https://stripe.com/en-ca/blog/give-your-agents-controlled-access-to-analyze-your-data-and-move-funds) reported more than 24,000 businesses using agent read access and announced controls for moving funds. Read access adoption cannot be counted as adoption of autonomous payments.
- [PayPal](https://www.paypal.com/us/money-hub/article/how-paypal-powers-ai-shopping) is pursuing checkout inside AI experiences. Approval and delegated checkout are already competitive areas.

## Opportunity register

| ID | Proposed customer benefit | First obstacle |
|---|---|---|
| 006 AI financial assistant | Describe a transfer by voice, text or invoice, review details and follow its outcome. | Existing bank assistants, customer trust and access to payment services. |
| 007 Financial intent infrastructure | Track recurring obligations, conditions, approval and reconciliation across multiple transactions. | Reliable execution and access to evidence over time. |
| 008 Independent financial agent | Coordinate balances, bills and unresolved payments across institutions. | Authorized cross-provider access and customer acquisition. |
| 009 Agent authorization | Give institutions evidence of who delegated which action, within what limits and with whose approval. | Established networks and complex institutional sales. |
| 010 Agent payment acceptance | Connect a merchant invoice to an approved transaction and matching order. | Adoption on both sides and competing standards. |
| 011 Financial outcome assurance | Explain whether the paid-for result happened and identify missing evidence. | Bank confirmation alone cannot establish fulfillment. Keep for read-only testing. |

## Why we stepped back

Two concerns dominate. Financial mistakes can be expensive and frequent escalation can eliminate the time saved. Banks and payment companies may resist workflow changes, require long procurement reviews or restrict pilot data. These are risks to validate with buyers, not conclusions about every institution.

## Reopen with a narrow test

Start with a merchant support team tracking refunds. Use synthetic cases first, then authorized sanitized cases with known outcomes. Compare staff time, false claims of completion, escalations and repeat contacts against current practice. Keep provider status, customer credit and unknown outcomes separate. No money moves.

Explore a merchant subscription only if there is reliable evidence, fewer repeat investigations and measurable savings after review. Stop if the required confirmation is inaccessible or every case still needs a specialist. See [payment operations](payment-operations.md) for related experiments.
