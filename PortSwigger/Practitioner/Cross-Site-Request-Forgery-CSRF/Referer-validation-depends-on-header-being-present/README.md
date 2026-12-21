# CSRF where Referer validation depends on header being present

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Fail-open request source validation

## Lab Objective

Demonstrate that the email-change endpoint can accept an authenticated request without verifying its source. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The email-change handler uses the HTTP `Referer` header to check where a request came from. When the header identifies an untrusted domain, the server rejects the request. When the header is absent, the server skips that decision and continues processing the update.

Browsers can legitimately omit `Referer` because of referrer policy or privacy settings. An absent header therefore leaves the request’s source unknown. Treating that state as acceptable gives a request with no source evidence an easier path to the handler than a request with an explicitly untrusted source.

This is the same fail-open pattern as the earlier token-presence lab. There, the missing input was the CSRF token. Here, it is the request metadata the application uses to verify the source.

## Methodology

1. **Establish a baseline.** Inspect a normal email update from the lab account in **Burp Suite → Proxy → HTTP history**. Record the `Referer`, any `Origin` header, and the stored email after the update.
2. **Document the validator’s decisions.** PortSwigger reports that an untrusted `Referer` triggers a rejection, while an absent header allows the update. Keep those cases distinct when documenting the behavior. The rejection establishes that the check exists. The accepted update establishes that the check is conditional.
3. **Verify account state independently.** Compare the stored email before and after each test. The application also enforces unique email addresses, so a duplicate-address rejection can obscure the source-validation result.
4. **Preserve the relevant evidence.** In a screenshot or request comparison, retain the presence or absence of the source headers and the corresponding response. Redact the session cookie and any personal email addresses.

## Exploitation Steps

The documented scenario involves a browser request carrying the viewer’s session cookie without a `Referer` header. The application uses the cookie to identify the account and proceeds through its fallback branch without verifying the request source.

The security impact occurs when the handler persists the replacement email. A before-and-after account view can establish that the write occurred. A **Solved** badge records whether PortSwigger accepted the result.

## Payloads

The relevant evidence is the difference between an explicitly untrusted source and an unknown source. The table assumes the request carries a valid session and the proposed email passes normal account validation.

| Source evidence | Documented lab behavior | Expected secure behavior |
| --- | --- | --- |
| `Referer` identifies the application | The ordinary account update can succeed. | Accept the update when the required CSRF and account checks pass. |
| `Referer` identifies an untrusted domain | The server rejects the request. | Reject and preserve the stored email. |
| `Referer` is absent and no independent CSRF proof is available | The server can proceed with the update. | Reject and preserve the stored email. |

## Screenshots

<!-- Add redacted Burp evidence comparing the untrusted and absent Referer cases. -->
<!-- Add the resulting account state or Solved badge if available. -->

## Root Cause

The source validator runs only when `Referer` is present. The fallback path reaches the email-update handler without establishing a trusted origin or requiring an independent CSRF token. The server treats missing evidence as permission to continue.

## Impact

A successful forged request changes the email address associated with a signed-in account. If the application uses the replacement address for recovery or security notifications before verifying it, those messages could be redirected.

## Remediation

- **Require session-bound CSRF proof.** Validate a CSRF token before processing cookie-authenticated email changes.
- **Validate the source when using header-based checks.** Prefer `Origin` when available. If `Referer` is an approved fallback, parse it as a URL and compare its scheme, host, and port against the expected origin.
- **Handle missing headers explicitly.** Reject requests that have neither verifiable source information nor independent CSRF proof.
- **Test the fallback and the write together.** Cover trusted, untrusted, absent, and malformed source headers. Assert that rejected requests leave the stored email unchanged.

## Key Takeaways

- An untrusted source and an unknown source are different inputs. Neither establishes that a sensitive request came through the application.
- A rejection test with an untrusted header exercises the validator. A missing-header test exercises the fallback.
- The persisted email is the evidence that the account update took effect.

## References

- [PortSwigger Web Security Academy — CSRF where Referer validation depends on header being present](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present)
- [PortSwigger Web Security Academy — Bypassing Referer-based CSRF defenses](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses)