# Implementation Guide

## Sprint 001

1. Configure Shopify Product Update Webhook.
2. Receive payload in n8n Webhook node.
3. Normalize Shopify fields.
4. Query Xero using SKU.
5. Normalize Xero response.
6. Merge Shopify and Xero records.
7. Execute JavaScript comparison.
8. Route to CREATE, UPDATE or SKIP.
9. Validate results in Xero.
