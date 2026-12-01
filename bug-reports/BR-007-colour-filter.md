# BR-007 — Light-blue jeans appear in Navy-filtered search results

**Application:** Marks & Spencer UK  
**URL:** https://www.marksandspencer.com/  
**Environment:** Windows 11; browser/version and account state not recorded  
**Severity:** Medium (proposed)  
**Reproducibility:** Observed; frequency not recorded  
**Source:** uTest practice cycle

## Preconditions

The Marks & Spencer UK homepage is open.

## Steps to reproduce

1. Click the **Search product, code or brand** field.
2. Enter `Jeans` and press Enter.
3. Open the **Colour** dropdown.
4. Select **Navy**.
5. Scroll to the bottom of the page and use the right arrow to navigate to page 2.
6. Repeat to navigate to page 3.
7. Open **Levi's Ribcage Flared Jeans**.

## Expected result

Only products available in Navy or a matching dark-navy shade appear while the Navy filter is active. Products available only in light blue are excluded.

## Actual result

Page 3 contains light-blue jeans, including Levi's Ribcage Flared Jeans. The product page lists only BELINDAS LIGHT, with no Navy or darker colour option.

## Attachments

- [Screenshot — product colour](../attachments/Bug7324172_1795620467245!Levi_s_Ribcage_Flared_Jeans__BELINDAS_LIGHT_.png)
- [Screenshot — second example](../attachments/Bug7324172_1795620467251!Second_Light_Blue_Example.png)
- [Recording — reproduction](../attachments/Bug7324172_1795620467248!Colour_Filter.mp4)

## Notes

Original practice-cycle reference: 7324172. The tester has confirmed that publication of these practice-cycle reports is permitted. A console log was uploaded but is not linked here pending a privacy review. Confirm exact browser/version, frequency and intended colour-filter semantics. Current live behavior has not been reverified here.
