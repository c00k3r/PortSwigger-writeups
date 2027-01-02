# Business Logic Vulnerabilities: Excessive Trust in Client-Side Controls

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Business Logic Flaw — Client-Side Enforcement of Server-Side Security (CWE-602)

## Lab Objective

Purchase the Lightweight l33t leather jacket with a store credit balance below its listed price.

## Vulnerability Overview

The store accepts a unit price from the browser and uses it to calculate the cart total. Checkout checks whether the customer's store credit covers that total, but the check relies on a price the customer can control. A value can pass numeric validation while still being the wrong price for the product.

## Exploitation

At the listed price, checkout rejects the order because the customer has insufficient store credit. The lab demonstrates that checkout can accept the same purchase when it calculates the total using a lower, client-supplied price.

**Untrusted input**

```text
price=<client-supplied value>
```

**Why it works**

The balance check runs against the cart total. By that point, the server has already treated the browser's price as authoritative. The balance check therefore approves a purchase that the customer's credit would not cover at the listed price.

## Impact

- Customers can purchase products below their intended prices, causing direct revenue loss.
- The order and payment records can agree with each other while both reflect an incorrect sale price.

## Remediation

- Look up the unit price on the server using the product ID and selected variant.
- Apply discounts, taxes, and shipping rules on the server. If checkout must honor a quote, store it server-side and bind it to the customer and cart.
- Use the same server-calculated total for the credit check, credit deduction, and order record.
- Add a regression test that verifies client-supplied prices cannot affect the amount charged.

## Key Takeaways

- Treat prices and totals received from the browser as untrusted input.
- Type and range checks can validate the shape of a price. The server must verify that the price is correct for the product.
- A correctly implemented balance check can still approve the wrong amount when it uses an untrusted total.

## Tools Used

- Burp Suite (Proxy and Repeater), as documented in the official lab walkthrough.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)