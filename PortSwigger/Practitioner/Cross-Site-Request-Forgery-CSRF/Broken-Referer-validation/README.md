# CSRF with broken Referer validation

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Improper request-origin validation

## Lab Objective

Demonstrate that the email-change handler can accept a request from an untrusted origin because its `Referer` check does not verify the actual origin of the URL. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The application uses the HTTP `Referer` header to decide whether an email-change request came from a trusted page. Its check looks for the application’s domain as text in the header. A URL can contain that text in a component that has no bearing on the origin. The origin is determined by the URL’s scheme, hostname, and port.

The distinction from lab 11 is where the validation fails. Lab 11 skips the check when the header is absent. Here, the server receives the header and runs the check, but the comparison can classify an untrusted URL as trusted.

Browser referrer policy also affects the evidence. A browser may send only the origin on a cross-origin request, even when the source document has a longer URL. The header observed on the wire is what the server actually validates.

## Methodology

1. **Establish the normal email-change flow.** Inspect a legitimate update in **Burp Suite → Proxy → HTTP history**. Record the `Referer`, any `Origin` header, and the stored email after the update.
2. **Review what the source check compares.** Distinguish a parsed origin comparison from a text search across the entire header. The important question is whether the validator makes its decision using the hostname and other origin components.
3. **Separate browser behavior from server behavior.** Record the `Referer` received by the application. The address bar shows the document URL, while the browser’s referrer policy determines how much of that URL reaches the server.
4. **Verify the account state.** Check the stored email after the request. The lab enforces email uniqueness, so a duplicate-address rejection should be recorded separately from a source-validation rejection.

## Exploitation Steps

The documented scenario shows that a cross-origin request can pass the application’s source check because the server recognizes trusted domain text without establishing that it belongs to the URL’s origin. When the request also carries the viewer’s authenticated session, the email handler can commit the update.

A redacted request capture establishes what source information the server received. A before-and-after account view establishes whether the handler persisted the change. A **Solved** badge can record the final lab outcome.

## Payloads

The evidence in this lab is the difference between the origin obtained by parsing the header and the result of the application’s text comparison. A defensive regression test should cover these cases.

| Validation case | Expected secure behavior |
| --- | --- |
| Parsed origin exactly matches an approved application origin | Continue only if the request also passes the required CSRF and account checks. |
| Parsed origin is untrusted, even though another URL component contains familiar domain text | Reject and preserve the stored email. |
| Source header is absent or malformed and no valid CSRF proof is present | Reject and preserve the stored email. |

## Screenshots

<!-- Add a redacted Burp capture showing the source header received by the server. -->
<!-- Add the persisted email change or Solved badge if available. -->

## Root Cause

The server searches an unparsed URL for trusted text and treats a match as evidence of a trusted origin. That comparison allows non-origin parts of the URL to influence a security decision. The email-change handler then treats the flawed decision as sufficient to perform a cookie-authenticated write.

## Impact

The lab demonstrates an unauthorized email change on a signed-in account. In production, the consequences depend on when the replacement address becomes trusted. Using it for password recovery or security notifications before verification could redirect those messages.

## Remediation

- **Require session-bound CSRF proof.** Validate a CSRF token before persisting cookie-authenticated account changes.
- **Compare complete origins.** Prefer `Origin` for source checks when available. If `Referer` is an approved fallback, parse it with a standard URL parser and compare the scheme, hostname, and port against an explicit allowlist.
- **Reject ambiguous source evidence.** Apply an explicit policy to missing or malformed headers. Never approve a request based on a substring match against a raw URL.
- **Test response and state together.** Cover approved origins, untrusted origins with misleading URL text, and missing or malformed source headers. Assert that rejected requests leave the email unchanged.

## Key Takeaways

- A domain name appearing in a URL does not establish that it is the URL’s hostname.
- Browser network captures show the header the server actually received, which can differ from the full source URL.
- Cover both missing-header fallback and incorrect origin matching when testing Referer-based defenses.

## References

- [PortSwigger Web Security Academy — CSRF with broken Referer validation](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-broken)
- [PortSwigger Web Security Academy — Bypassing Referer-based CSRF defenses](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses)