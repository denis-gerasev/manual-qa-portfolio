**Site:**  thriftbooks.com  
**Charter:** search box \+ filters  
**Time spent:** 30 min

## **Finding 1**

Bug: exclude filter fails to exclude entered condition

Environment: Firefox 149.0.2, Windows 11, not logged in, [https\://www\.thriftbooks.com/](https://www.thriftbooks.com/)

[https\://www\.thriftbooks.com/browse/?b.search=\#b.s=mostPopular-desc\&b.p=1\&b.pp=50\&b.oos\&b.a.e%5B%5D=Good\&b.tile](https://www.thriftbooks.com/browse/?b.search=#b.s=mostPopular-desc&b.p=1&b.pp=50&b.oos&b.a.e%5B%5D=Good&b.tile)

Precondition: Empty query search page is open ("Sort by: Most popular", "Show out of stock items" are enabled by default)

Steps to reproduce:

1. Click "Select tile view", instead of grid, to enable display of tags under items  
2. Scroll down to the Exclude filter on the left side  
3. Type "Good" in Exclude input field  
4. Press Enter

Expected result: Items with the Good condition should be excluded from the results

Actual result: After entering Good in the Exclude field and pressing Enter, items labeled with the Good condition remain visible in the results

Reproduced 3/3 times

Severity: Medium

Screenshots: [https\://imgur.com/a/XB6CPaC](https://imgur.com/a/XB6CPaC)

## **Finding 2**

Usability Issue: Price Range input keeps entered value after focus is lost although filter is not applied

- Preconditions: Search page is open  
- Steps:  
1. Scroll down to Price Range  
2. Click "\$min" input field  
3. Enter 5  
4. Click outside the input field without pressing Enter  
- Actual: The entered value remains visible in the \$min input field, but the price filter is not applied  
- Expected: The interface should clearly reflect that the price filter is not active. An unapplied value should not remain visible as if the filter has already been applied.  
- Severity: Low

