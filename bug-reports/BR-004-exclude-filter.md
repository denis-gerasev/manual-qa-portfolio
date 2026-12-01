# BR-004 — Exclude filter does not remove items with the selected condition

**Application:** ThriftBooks  
**URL:** https://www.thriftbooks.com/  
**Environment:** Debian, Chrome 158.0.8127.88, logged-out user (original session)  
**Severity:** Medium (proposed)  
**Reproducibility:** 3/3 originally; reproduced again by the tester

## Preconditions

<!-- Open the [empty-query browse page](https://www.thriftbooks.com/browse/?b.search=#b.s=mostPopular-desc&b.p=1&b.pp=50&b.oos&b.tile). Most popular sorting and Show out of stock items are enabled.
-->
## Steps to reproduce (uTest format)



Open the (homepage link) 
Click on search icon for an empty query search
Click on cross for the selected by default filter on the left "Show Out Of Stock Items"
Scroll to the "Exclude" filter.
Enter "Good" in the "Exclude" field.
Press Enter
Scroll up and select tile view instead of grid view so item tags are visible.

## Expected result

Items with the Good condition are excluded from the results.

## Actual result

Items labeled Good remain visible after the filter is submitted.

## Attachments

[Original screenshots (external)](https://imgur.com/a/XB6CPaC) — link not independently verified.

## Notes

Original exploratory session: search and filters (30 minutes, shared with BR-005). Tester confirmed the behavior again in a later check; exact retest date, environment and new evidence have not been recorded here. Expected behavior is based on the filter label; confirm the documented filter semantics if available.
