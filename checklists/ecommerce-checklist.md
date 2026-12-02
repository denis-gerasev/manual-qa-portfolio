# E-commerce testing checklist

**Product:** [True Skate Merch](https://trueskatemerch.com/)  
**Execution:** Not run

## Scope

Homepage and product navigation, responsive layout, search (including basic input validation and empty results), cart and navigation to checkout.

## Out of scope

Checkout form, payment and order submission; external registration/login pages.

## Checks

| ID | Area | Check |
| --- | --- | --- |
| CL-001 | Navigation | Product cards open the corresponding product pages |
| CL-002 | Navigation | Site logo returns to the homepage |
| CL-003 | Navigation | Browser Back returns to the preceding page without breaking navigation |
| CL-004 | Responsiveness | Core content and controls remain usable at mobile width |
| CL-005 | Responsiveness | Text does not overlap other content at mobile width |
| CL-006 | Responsiveness | Core buttons remain visible and operable at mobile width |
| CL-007 | Search | Suggestions are relevant to the entered query |
| CL-008 | Search | Submitting a valid product query displays relevant results |
| CL-009 | Search | Special characters in a query do not cause an unhandled error |
| CL-010 | Search | A query with no matching products displays a clear empty state |
| CL-011 | Cart | A selected product can be added to the cart |
| CL-012 | Cart | A second free gift cannot be added when the one-free-gift rule applies |
| CL-013 | Cart | Changing quantity updates the displayed quantity and totals |
| CL-014 | Cart | Removing an item removes it from the cart |
| CL-015 | Cart | The checkout button opens the checkout page |
| CL-016 | Cart | Cart contents persist during normal browsing |
