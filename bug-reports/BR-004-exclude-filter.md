# BR-004 — Exclude filter does not remove items with the selected condition

**Application:** ThriftBooks  
**URL:** https://www.thriftbooks.com/  
**Environment:** Windows 11, Firefox 149.0.2, logged-out user (original session)  
**Severity:** Medium (proposed)  
**Reproducibility:** 3/3 originally; reproduced again by the tester

## Preconditions

Open the [empty-query browse page](https://www.thriftbooks.com/browse/?b.search=#b.s=mostPopular-desc&b.p=1&b.pp=50&b.oos&b.tile). Most popular sorting and Show out of stock items are enabled.

## Steps to reproduce

1. Select tile view instead of grid view so item tags are visible.
2. Scroll to the **Exclude** filter.
3. Enter `Good` in the Exclude field.
4. Press Enter.

## Expected result

Items with the Good condition are excluded from the results.

## Actual result

Items labeled Good remain visible after the filter is submitted.

## Attachments

[Original screenshots (external)](https://imgur.com/a/XB6CPaC) — link not independently verified.

## Notes

Original exploratory session: search and filters (30 minutes, shared with BR-005). Tester confirmed the behavior again in a later check; exact retest date, environment and new evidence have not been recorded here. Expected behavior is based on the filter label; confirm the documented filter semantics if available.
