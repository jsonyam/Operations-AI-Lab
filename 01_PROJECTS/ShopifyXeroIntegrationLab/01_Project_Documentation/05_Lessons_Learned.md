# Lessons Learned

## Key Learnings

- Webhooks are more efficient than polling.
- SKU should be the unique business key.
- Querying Xero by SKU is more efficient than downloading all items.
- JSON serialization prevents payload errors.
- Separate CREATE and UPDATE paths simplify maintenance.
