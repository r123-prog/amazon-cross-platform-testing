# Amazon Cross-Platform Testing – Test Summary Report

Prepared by: [Name] | Version 1.0 | Report date: December 23, 2026 | Test period: [start date] – [end date]

## 1. Overview

This report summarizes the results of the Amazon cross-platform testing. The same 45 test cases were run on the **Web browser**, the **Android app** and the **iOS app**, and the Android emulator was compared with the real Android device. The results come from `Amazon_Test_Cases.xlsx` and `bug_report.xlsx`, and follow the scope and exit criteria of the Test Plan.

## 2. Overall Result

**The application is not ready for sign-off.** The core purchase flow (checkout, address, payment, order, order history and tracking) passed on all platforms. However, 19 of the 45 scenarios (42%) behave differently or fail on at least one platform, **17 bugs are open** and 6 of them have High severity. None of the proposed exit criteria is met yet (see section 8).

| Measure | Result |
|---|---|
| Test cases | 45 |
| Passed on all platforms (consistent) | 26 (57.8%) |
| Failed on at least one platform | 19 (42.2%) |
| Blocked | 0 |
| Bugs reported | 17 (all Open) |
| High severity bugs | 6 |

## 3. Test Execution by Platform

| Platform | Total | Passed | Failed | Not Executed | Execution % | Pass rate (of executed) |
|---|---|---|---|---|---|---|
| Web | 45 | 40 | 3 | 2 | 95.6% | 93.0% |
| Android | 45 | 29 | 16 | 0 | 100% | 64.4% |
| iOS | 45 | 30 | 14 | 1 | 97.8% | 68.2% |

Execution % = (Passed + Failed + Blocked) / Total. Pass rate = Passed / (Passed + Failed + Blocked).

The Web browser is clearly the most stable platform. Both mobile apps fail about five times more cases than Web, and 11 failures are the same on Android and iOS, which suggests shared causes in the apps.

## 4. Results by Feature

| Feature | Test cases | Passed | Failed | Pass rate |
|---|---|---|---|---|
| User Registration | 2 | 1 | 1 | 50% |
| Login and Logout | 4 | 3 | 1 | 75% |
| Product Search | 4 | 1 | 3 | 25% |
| Search Filters | 2 | 2 | 0 | 100% |
| Product Details | 2 | 1 | 1 | 50% |
| Product Images | 1 | 1 | 0 | 100% |
| Add to Cart | 2 | 2 | 0 | 100% |
| Remove from Cart | 2 | 1 | 1 | 50% |
| Update Product Quantity | 2 | 0 | 2 | 0% |
| Wishlist | 2 | 0 | 2 | 0% |
| Checkout | 2 | 2 | 0 | 100% |
| Address Management | 2 | 2 | 0 | 100% |
| Payment Methods | 2 | 2 | 0 | 100% |
| Order Placement | 2 | 2 | 0 | 100% |
| Order History | 1 | 1 | 0 | 100% |
| Order Tracking | 1 | 1 | 0 | 100% |
| Product Reviews | 2 | 2 | 0 | 100% |
| Navigation and Menus | 3 | 0 | 3 | 0% |
| Error Messages | 2 | 1 | 1 | 50% |
| Session Management | 2 | 1 | 1 | 50% |
| Language and Localization | 1 | 0 | 1 | 0% |
| Marketplace and Region | 1 | 0 | 1 | 0% |
| Account and Profile | 1 | 0 | 1 | 0% |
| **Total** | **45** | **26** | **19** | **57.8%** |

## 5. Failed Test Cases

| Test case | Scenario | Failed on | Linked bug |
|---|---|---|---|
| TC-002 | Registration with empty or invalid fields | Android, iOS | None in the bug report |
| TC-007 | Search with special characters | Android, iOS | BUG-02 |
| TC-008 | Search for an out-of-stock product | Web, Android | BUG-07 |
| TC-012 | External link on the product page (Free Trial) | iOS | None in the bug report |
| TC-016 | Remove one product from the cart | Android, iOS | None in the bug report |
| TC-018 | Decrease quantity with repeated taps | Android, iOS | BUG-01 |
| TC-019 | Exceed the maximum quantity | Android, iOS | None in the bug report |
| TC-020 | Add to wishlist and open the wishlist | Android, iOS | BUG-03 |
| TC-021 | Wishlist: Start Shopping and search | Android, iOS | BUG-04, BUG-10 |
| TC-034 | Navigation bar labels and icons | iOS | BUG-05 |
| TC-035 | AI assistant icon | Web, Android, iOS | None in the bug report |
| TC-036 | Open a category after changing the region | Android, iOS | BUG-08, BUG-16, BUG-17 |
| TC-038 | Confirmation prompt | Android | BUG-06 |
| TC-040 | Stay signed in after changing the region | Android | BUG-09 |
| TC-041 | Switch the language to Arabic | Web, Android, iOS | BUG-12 |
| TC-042 | Switch the marketplace back to Egypt | Android | BUG-11 |
| TC-043 | Login without an extra step | iOS | BUG-13 |
| TC-044 | Best Seller label | Android | BUG-14 |
| TC-045 | Manage Profile | Android, iOS | BUG-15 |

## 6. Defect Summary

### 6.1 By severity and status

| Severity | Count | Status |
|---|---|---|
| High | 6 | All Open |
| Medium | 5 | All Open |
| Low | 6 | All Open |
| **Total** | **17** | **All Open** |

### 6.2 By platform

A bug that affects several platforms is counted once per platform.

| Platform | Bugs |
|---|---|
| Web | 3 |
| Android (real device or emulator) | 15 |
| iOS | 11 |

### 6.3 High severity bugs

| Bug | Problem | Platform |
|---|---|---|
| BUG-07 | Out-of-stock search returns in-stock products | Android, iOS (as listed in the bug report) |
| BUG-08 | Category products not shown after changing the region | Android (real device), iOS |
| BUG-09 | Signed-in user is asked to sign in again after changing the region | Android emulator |
| BUG-11 | Saudi content and SAR prices remain after switching back to Egypt | Android emulator |
| BUG-15 | Manage Profile does nothing until the country is changed | Android (real device), iOS |
| BUG-16 | Selecting a category on the Canada marketplace shows no products | Android (real device), iOS |

## 7. Key Findings

1. **The core purchase flow is stable.** Checkout, address, payment, order placement, order history, tracking, reviews, filters and add to cart passed on all platforms.
2. **The mobile apps carry most of the risk.** Web has 3 failed cases; Android has 16 and iOS has 14.
3. **Changing the region or marketplace is the weakest area.** It affects categories (BUG-08, BUG-16), the signed-in session (BUG-09), content and currency (BUG-11) and Manage Profile (BUG-15).
4. **Search needs attention.** Special characters, out-of-stock products and the Best Seller label give wrong or different results.
5. **Localization is incomplete.** Arabic and English text is mixed after switching language, on all three platforms.
6. **Cart and wishlist behavior is inconsistent on the apps.** Quantity changes, item removal, the quantity limit and wishlist access fail on both Android and iOS.
7. **The emulator is not a reliable stand-in for the real device.** Several results differ between them (BUG-09, BUG-10, BUG-11), so important cases should be confirmed on the real device.

## 8. Exit Criteria Assessment

| Exit criterion (from the Test Plan) | Result | Status |
|---|---|---|
| All test cases executed on all platforms | TC-042 not executed on Web and iOS; TC-045 not executed on Web | Not met |
| All Critical and High priority cases executed on all platforms | TC-042 and TC-045 are High priority and not fully executed | Not met |
| No open High severity bug | 6 open | Not met |
| Every failed test case linked to a bug | 5 failed cases have no bug in the bug report | Not met |
| Pass rate of at least 95% on each platform | Web 93.0%, Android 64.4%, iOS 68.2% | Not met |

## 9. Open Items and Data Issues

- **Not executed:** TC-042 on Web and iOS, and TC-045 on Web.
- **Failed cases without a bug:** TC-002, TC-012, TC-016, TC-019 and TC-035 failed but have no matching bug in the current bug report. Either add the bugs or review the test results.
- **Platform lists:** BUG-01, BUG-02 and BUG-03 list Web as affected, but TC-018, TC-007 and TC-020 passed on Web. BUG-07 lists iOS, but TC-008 failed on Web and Android and passed on iOS. BUG-12 lists only Android, but TC-041 failed on all three platforms. These should be checked.
- **Bug numbering:** the Related Bug ID column in the test cases file still uses older bug numbers and does not match the bug report.
- **Missing details:** the action in BUG-06 and the exact error message texts in BUG-17 are not recorded.

## 10. Recommendation and Next Steps

1. Fix and retest the 6 High severity bugs first, then the Medium ones.
2. Execute the three open test cases (TC-042 on Web and iOS, TC-045 on Web).
3. Resolve the five failed cases that have no bug, and correct the platform lists.
4. Align the bug numbers in the test cases file and the comparison file with the bug report.
5. Run a retest and regression cycle on the failed features, confirming key results on the real devices.
6. Issue a final test summary after the retest.

## 11. Approval

| Name | Role | Signature | Date |
|---|---|---|---|
| [Name] | Test Lead | | |
| [Name] | Project Owner | | |
