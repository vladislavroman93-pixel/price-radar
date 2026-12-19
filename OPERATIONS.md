# VariantReady — manual pilot operating procedure

This is an internal checklist for delivering the first small CSV cleanup job safely and consistently.

## Before accepting a file
- Confirm the client owns or is authorised to share the supplier file.
- Ask for a copy, never the only original.
- Ask the client to remove customer names, addresses, emails, payment data, passwords, and unrelated confidential columns.
- Confirm source format, row count, target platform, expected output format, deadline, and whether variant rows represent separate SKUs.
- Review a small redacted sample first. Do not promise that every issue can be fixed automatically.
- Confirm the exact scope and price in writing before work begins. Proposed pilot: $29 USD, up to 100 product rows; not yet validated by paid orders.
- Do not accept payment until a real payment method and refund process have been configured and tested.

## Processing checklist
1. Save an untouched source copy and record its filename, date, and row count.
2. Identify the delimiter, encoding, header row, and quoting conventions.
3. Map source columns to the requested output columns. Record every mapping.
4. Check blank product titles, blank/repeated SKUs, duplicate headers, inconsistent row widths, malformed prices, malformed image URL shapes, and inconsistent option values.
5. Check product/variant grouping. Do not merge or split rows unless the intended relationship is unambiguous.
6. Never invent missing SKU, price, stock, size, colour, handle, or image URL values.
7. Keep uncertain items in an exception list and ask the client.
8. Make only agreed edits in a separate output copy.
9. Re-open the output and validate row counts, headers, quoting, and changed values.
10. Compare the output with the source and produce a change log.

## Deliverables
- `prepared.csv`: the cleaned output, only after the client confirms the target schema.
- `issues.csv` or `issues.json`: row, column, issue, severity, and proposed resolution.
- `change-log.md`: source value, output value, reason, and whether the client approved it.
- Short handoff note listing unresolved issues and what was not checked.

## Boundaries
- No access to the client's Shopify admin.
- No direct product uploads or changes to a live store.
- No guarantee of successful Shopify import.
- No verification of whether a remote image URL is publicly accessible unless separately checked and explicitly in scope.
- Do not retain client files longer than necessary; delete working copies after delivery and confirmation.
- Do not use client data in public examples without explicit written permission.

## Pre-delivery quality gate
- [ ] Source file unchanged and retained only as long as needed.
- [ ] Output opens correctly as UTF-8 CSV.
- [ ] Header names and column order match the agreed target.
- [ ] Row count reconciled; additions/removals explained.
- [ ] Variant groups and SKUs preserved unless approved otherwise.
- [ ] Every edit appears in the change log.
- [ ] Uncertain values are flagged, not guessed.
- [ ] Issue report and handoff note included.
