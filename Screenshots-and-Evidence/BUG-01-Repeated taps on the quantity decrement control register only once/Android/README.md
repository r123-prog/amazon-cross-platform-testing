# BUG-01: Repeated taps on the quantity decrement (-) control register only once

**Platforms affected:** Android, iOS, Web  
**Severity:** Medium  
**Related test case:** TC-018

**Expected result:** Quantity is reduced by three and the subtotal is recalculated correctly.

**Actual result:** Tapping the decrement (-) control 3 times reduces the quantity only once.
