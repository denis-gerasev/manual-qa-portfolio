**Title:** Debian - Search - Items with the specified condition remain after applying Exclude filter  
**Application:** ThriftBooks  
**Environment:** Debian, Google Chrome 158.0.8127.88, logged-out user  
**Issue type:** Functional  
**Frequency:** Every time  
**Severity:** Medium  
**Priority:** Medium

**Actions performed:**

1. Open https://www.thriftbooks.com/
2. Click the search icon without entering a query
3. Click the × next to the default "Show Out of Stock Items" filter on the left
4. Scroll to the "Exclude" filter
5. Enter "Good" in the "Exclude" field
6. Press Enter
7. Scroll up and switch from grid view to tile view to display item tags

**Expected result:**

Items labeled with the "Good" condition are excluded from the search results.

**Actual result:**

Items labeled "Good" remain visible in the search results after applying the Exclude filter.

**Attachments:**

[Watch screen recording](../attachments/thriftbooks-exclude-filter.mp4)
