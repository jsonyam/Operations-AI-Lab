# Solution Architecture

## Architecture

```text
Shopify Product Updated
        │
        ▼
     Webhook
        ▼
Normalize Shopify
        ▼
Lookup Xero by SKU
        ▼
Normalize Xero
        ▼
Merge
        ▼
JavaScript Compare
        ▼
CREATE / UPDATE / SKIP
```

## Design Principles
- Shopify is the source of truth.
- SKU is the business key.
- Event-driven integration.
- Targeted Xero lookup.
