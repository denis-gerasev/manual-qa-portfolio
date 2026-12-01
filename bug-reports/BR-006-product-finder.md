# BR-006 — Moisturiser finder result shows a grey box instead of purchase controls

**Application:** Clarins UK  
**URL:** https://www.clarins.co.uk/  
**Environment:** Windows 11; browser/version and account state not recorded  
**Severity:** Medium (proposed)  
**Reproducibility:** Observed; frequency not recorded  
**Source:** uTest practice cycle

## Preconditions

The Clarins UK homepage is open.

## Steps to reproduce

1. Click **Services** in the navigation bar.
2. Scroll to Finders, under **Browse our online Beauty Tools**.
3. Select **Moisturiser finder**.
4. Click **Find my perfect moisturiser in 30 seconds!**.
5. Choose **Hydration**, **Energize**, **In the day**, and **Dry** in the quiz.

## Expected result

The recommended product is displayed with its price, purchase options, quantity selector and a working **Add to bag** button.

## Actual result

The recommended product, price and One time purchase / Subscription options load, but the quantity selector and Add to bag button are replaced by an empty grey box. The product cannot be added directly from the quiz.

## Attachments

- [Screenshot — actual result](../attachments/Bug7319099_1795095874194!Add_to_Bag_Grey_Box.png)
- [Recording — reproduction](../attachments/Bug7319099_1795095874203!Add_to_Bag_Grey_Box.mp4)
- [Screenshot — working example](../attachments/Bug7319099_1795108291252!Add_to_Bag_Working_Example.png)

## Notes

Original practice-cycle reference: 7319099. The tester has confirmed that publication of these practice-cycle reports is permitted. Confirm the exact browser/version, reproducibility and whether a workaround exists. Current live behavior has not been reverified here.
