# RefundDesk

A learning project: AI agents handle refunds over REST microservices, using RAG for policy rules, MCP tools and human approval. Test payments and made-up data only.

**Status:** in progress.

## Refund journey

| Step | What happens | What can go wrong |
|---|---|---|
| 1. Request | Customer asks for a refund | |
| 2. Find order | Look up the order and payment | |
| 3. Check policy | Find the rule that applies | |
| 4. Decide | Propose approve or reject | |
| 5. Approve | A person confirms | |
| 6. Move money | Refund through the payment service | |
| 7. Update records | Mark order and payment refunded | |
| 8. Tell customer | Send the outcome | |