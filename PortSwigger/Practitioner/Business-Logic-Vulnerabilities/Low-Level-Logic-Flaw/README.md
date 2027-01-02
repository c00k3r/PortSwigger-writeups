# Business Logic Vulnerabilities: Low-Level Logic Flaw

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Business Logic Flaw — Integer Overflow or Wraparound (CWE-190)

## Lab Objective

Purchase the Lightweight l33t leather jacket with $100 in store credit. The jacket costs $1,337.00, so a normal checkout rejects the purchase. The lab demonstrates how an overflow in the cart total can make checkout accept an order whose actual value exceeds the available credit.

## Vulnerability Overview

The application stores prices as integer cents. The jacket's $1,337.00 price is represented as `133700`. Using integer cents avoids floating-point rounding for currency, but the integer type still needs enough range to represent every valid subtotal and order total.

The lab's cart arithmetic behaves like a signed 32-bit integer. That representation can hold values from `-2,147,483,648` through `2,147,483,647` cents. When the cart calculation exceeds the upper bound, the stored result wraps into the negative range. Checkout then uses the wrapped amount for its store-credit check.

The cart limits how many units can be added in one request. That limit applies to each update, while the arithmetic operates on the accumulated cart. A series of individually valid updates can therefore push the calculation outside its representable range.

## Exploitation

**Relevant cart input**

```text
quantity=<units to add in this update>
```

**Arithmetic boundary**

```text
Maximum signed 32-bit value     2,147,483,647 cents
Mathematical value plus one     2,147,483,648 cents
Wrapped signed 32-bit value    -2,147,483,648 cents
```

| Cart behavior | What it shows |
| --- | --- |
| A single jacket costs more than the account's available credit. | The ordinary checkout path rejects the purchase at the listed price. |
| The cart accepts bounded quantity increases while the accumulated quantity grows. | The per-request quantity limit leaves the aggregate cart value unbounded for the purposes of the calculation. |
| Adding positive-price items can make the displayed total jump from a large positive amount to a large negative amount. | The sum has crossed the signed integer boundary. The negative amount represents an arithmetic error. |
| Checkout can accept a cart containing the jacket when the wrapped total is nonnegative and within the credit balance. | The checkout comparison operates on the stored total without detecting that it no longer represents the cart's value. |

**Why it works**

Once the total wraps, additional positive amounts can bring the stored number back toward zero. The final credit check can compare two valid-looking numbers and still make the wrong decision because the cart arithmetic has already lost the true total. This is also why rejecting negative totals alone leaves a gap. A wrapped result can eventually become a small positive amount.

## Impact

- A customer can place an order at a fraction of the actual catalog value while the stored total appears to fit within the available credit.
- Billing and order records can become inconsistent with the quantities accepted for purchase if both rely on the wrapped total.
- The vulnerable input is a positive quantity update. Validation that only rejects negative quantities would still allow this failure.

## Remediation

- Use a monetary representation with enough range for the largest supported order. Use checked multiplication for unit price times quantity and checked addition for line subtotals. Reject the update if either calculation exceeds the supported range.
- Enforce server-side limits on the resulting per-item quantity and aggregate cart value. Check those limits whenever an update changes the cart.
- Recompute the complete total from trusted prices and validated quantities at checkout. Require a successful calculation before checking the balance, deducting credit, or recording the order.
- Add regression tests for the largest supported cart, an update that exceeds the limit, and repeated valid updates that would cross the aggregate limit. Verify that a rejected update leaves the previous cart and credit balance intact.

## Key Takeaways

- Integer cents solve a rounding problem. They still require a defined numeric range and explicit handling when arithmetic exceeds it.
- Per-request validation and aggregate validation protect different operations. The application needs both when cart updates accumulate.
- An affordability check is only as reliable as the arithmetic that produced the amount being compared.

## Tools Used

- **Burp Suite Proxy** to inspect the cart and checkout traffic.
- **Burp Repeater** to inspect individual cart updates and their effects.
- **Burp Intruder** to observe how repeated updates affect the accumulated cart value. PortSwigger also lists Turbo Intruder as an option.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-low-level)