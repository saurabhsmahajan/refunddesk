# RefundDesk

A learning project: AI agents handle refunds over REST microservices, using RAG for policy rules, MCP tools and human approval. Test payments and made-up data only.

**Status:** in progress.

## Refund journey

| Step | What happens | What can go wrong |
|---|---|---|
| 1. Request | Customer asks for a refund | Unclear request, duplicate request, or someone posing as the customer |
| 2. Find order | Look up the order and payment | Order not found, belongs to another customer, payment never completed, or order found but no amount was charged to refund |
| 3. Check policy | Find the rule that applies | Outdated or conflicting rule, or no rule covers the case |
| 4. Decide | Propose approve or reject | Wrong amount, already refunded, or decision can't be explained |
| 5. Approve | A person confirms | Wrong approver, approval without checking, or request waits too long |
| 6. Move money | Refund through the payment service | Paid twice, provider rejects it, or timeout with unknown result |
| 7. Update records | Mark order and payment refunded | Money moved but records not updated |
| 8. Tell customer | Send the outcome | Message not sent, wrong outcome, or personal data exposed |