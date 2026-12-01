# E-commerce testing checklist

**Application:** [True Skate Merch](https://trueskatemerch.com/)  
**Environment:** To be recorded during execution  
**Execution:** Not run

## Scope

Homepage and product navigation, responsive layout, search (including basic input validation and empty results), cart and navigation to checkout.

## Out of scope

Checkout form, payment and order submission; external registration/login pages.

## Checks

| ID | Area | Check | Status |
| --- | --- | --- | --- |
| CL-001 | Navigation | Product cards open the corresponding product pages. | Not run |
| CL-002 | Navigation | Clicking the site logo returns to the homepage. | Not run |
| CL-003 | Navigation | Browser Back returns to the preceding page without breaking navigation. | Not run |
| CL-004 | Responsiveness | At a mobile-width viewport, core content and controls remain usable. | Not run |
| CL-005 | Responsiveness | Text does not overlap other content at mobile width. | Not run |
| CL-006 | Responsiveness | Core buttons remain visible and operable at mobile width. | Not run |
| CL-007 | Search | Suggestions are relevant to the entered query. | Not run |
| CL-008 | Search | Submitting a valid product query displays relevant results. | Not run |
| CL-009 | Search | Special characters in a query do not cause an unhandled error. | Not run |
| CL-010 | Search | A query with no matching products displays a clear empty state. | Not run |
| CL-011 | Cart | A selected product can be added to the cart. | Not run |
| CL-012 | Cart | If the one-free-gift rule applies, a second free gift cannot be added. | Not run |
| CL-013 | Cart | Changing quantity updates the displayed quantity and totals. | Not run |
| CL-014 | Cart | Removing an item removes it from the cart. | Not run |
| CL-015 | Cart | The checkout button opens the checkout page. | Not run |
| CL-016 | Cart | Cart contents persist during normal browsing. | Not run |

Record viewport sizes, browser/device, test date and actual observations when executing. Confirm promotional conditions before evaluating the free-gift check; mark it not applicable if no such promotion exists.
