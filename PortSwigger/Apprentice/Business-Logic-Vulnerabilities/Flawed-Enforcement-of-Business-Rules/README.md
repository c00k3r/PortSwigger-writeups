# Business Logic Vulnerabilities: Flawed Enforcement of Business Rules

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Business Logic Flaw — Improper Enforcement of a Single-Use Coupon Rule (CWE-841)

## Lab Objective

Purchase the Lightweight l33t leather jacket using the available store credit. The lab demonstrates how duplicate discounts can reduce the final order total enough for checkout to accept the purchase.

## Vulnerability Overview

The store offers two promotions through different channels. It displays one coupon as a new-customer offer and issues the other after a newsletter signup. Checkout accepts both promotions and is expected to prevent the same coupon from contributing a discount more than once per order.

The checkout rejects an immediate duplicate and tells the customer the coupon has already been applied. That response suggests the single-use rule is working. However, the lab shows that a previously applied coupon can be accepted again after the order's promotion state changes. Each accepted duplicate contributes another discount to the total.

The observed behavior is consistent with a check that considers the most recently applied coupon instead of the complete set of coupons already applied to the order. PortSwigger documents the behavior from the checkout interface. The underlying storage and implementation are inferred from that behavior.

## Exploitation

**Relevant checkout input**

```text
coupon=<promotion code>
```

| Checkout behavior | What it establishes |
| --- | --- |
| Checkout accepts each of the two distinct promotions. | The order supports more than one eligible promotion. |
| Checkout rejects an immediate repeat of a coupon. | A duplicate check exists and catches at least one case. |
| Checkout can accept a coupon that has already contributed a discount to the same order. | The check fails to enforce uniqueness across the order's full promotion history. |
| Each accepted duplicate further reduces the amount due. | The pricing calculation counts the duplicate as a new discount, and checkout compares the resulting total with the customer's store credit. |

**Why it works**

The rule applies to the entire order. Once a coupon contributes to an order's discount, its presence should remain relevant to every subsequent coupon submission for that order. The rejection message describes the rule correctly, but the test behind it covers only part of the order's state. The store-credit check then trusts a total that includes discounts the customer was never entitled to receive repeatedly.

## Impact

- Customers can pay less than the promotion terms allow while using valid store-issued coupons.
- Order and payment records can agree on the charged amount while concealing a pricing error. The discrepancy appears when the discounts are checked against the promotions the order was eligible to receive.
- Any product eligible for the same checkout workflow could be underpriced if the application applies the same duplicate check to it.

## Remediation

- Track each applied promotion on the server using its canonical promotion ID. Check the full set of applied promotions before accepting another redemption.
- Enforce uniqueness for single-use promotions at the persistence layer. For example, a unique constraint on the order ID and promotion ID prevents concurrent submissions from recording the same promotion twice when each promotion may apply only once per order.
- Recalculate the total from validated line items and accepted promotions before deducting store credit or finalizing the order.
- Test both immediate duplicates and duplicates submitted after the promotion state changes. Verify that rejection leaves the total unchanged and that two distinct promotions can still coexist when stacking is allowed.

## Key Takeaways

- A single-use rule is a property of the order's complete promotion history. A check that passes for an immediate duplicate can still fail once the order state changes.
- The validity of a coupon and its eligibility for a particular order are separate checks. A genuine coupon can be ineligible because that order has already used it.
- Regression tests should verify both the rejection message and the final amount due. The order total shows whether the duplicate actually affected pricing.

## Tools Used

- Web browser and the lab's storefront, newsletter signup, and checkout interfaces. The official walkthrough uses these interfaces to observe coupon acceptance and changes to the order total.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules)