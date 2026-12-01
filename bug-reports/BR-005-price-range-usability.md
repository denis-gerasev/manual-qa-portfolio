# BR-005 — Unapplied minimum price remains visible after focus leaves the field

**Application:** ThriftBooks  
**URL:** https://www.thriftbooks.com/  
**Environment:** Windows 11, Firefox 149.0.2, logged-out user (original exploratory session)  
**Severity:** Low (proposed)  
**Reproducibility:** Observed; frequency not recorded  
**Finding type:** Usability

## Preconditions

The search results page is open.

## Steps to reproduce

1. Scroll to **Price Range**.
2. Click the minimum price input.
3. Enter `5`.
4. Click outside the field without pressing Enter.

## Expected result

The UI makes it clear that the entered value has not been applied (for example, by indicating a pending change or requiring an explicit apply action).

## Actual result

The entered minimum price remains visible, but the filter is not applied.

## Attachments

No attachment currently available in the repository.

## Notes

Historical practice finding (March–April 2026); current behavior has not been reverified. This is a usability concern rather than a confirmed violation of a functional requirement. Original exploratory session: search and filters (30 minutes, shared with BR-004).
