# Broken brute-force protection, multiple credentials per request

## Platform

PortSwigger Web Security Academy

## Difficulty

Expert

## Vulnerability Category

Authentication vulnerabilities / Broken brute-force protection / Insufficient request validation

## Lab Objective

Demonstrate that a login endpoint can perform multiple password checks within a single HTTP request even though its brute-force protection treats that request as one attempt. The lab’s success condition is accessing the protected **My account** page for the simulated user `carlos`.

## Vulnerability Overview

The normal login form sends a JSON request with one username and one password. The backend also accepts input that represents multiple candidate credentials and can evaluate more than one within the same request. This creates a mismatch between the number of requests the limiter sees and the number of password checks the authentication service performs.

The earlier IP-block lab demonstrated a problem with **when the counter resets**. This lab demonstrates a problem with **what the counter measures**. Even a counter that resets correctly cannot enforce its intended limit if one counted request can trigger multiple password checks.

The same principle appeared in the GraphQL brute-force lab. There, the mismatch came from GraphQL execution. Here, it comes from how a conventional JSON login handler accepts and processes credential input.

## Methodology

1. **Capture the normal login flow.** In **Burp Suite → Proxy → HTTP history**, inspect an ordinary login request. Record the content type and the expected data types for its credential fields. Compare the responses for a failed sign-in and a successful sign-in using a disposable account.
2. **Review the request contract at the server.** Check whether the handler enforces exactly one username and one password before invoking authentication. In a fixed implementation, an unexpected field type should fail validation before any credential checks run.
3. **Compare requests with actual verification attempts.** In a defensive review, use application logs or authentication-service metrics to distinguish incoming requests from password checks. A rate-limit counter in a response can show what the limiter counted. It cannot establish how many checks the backend performed.
4. **Verify the resulting identity.** A redirect can indicate that the login path advanced. Account-specific content on a protected page establishes that the server granted authenticated access and identifies the account.

## Exploitation Steps

PortSwigger documents that a single login request can cause the backend to evaluate multiple credential candidates. This weakens the brute-force defense because each backend check does not independently consume the attempt budget. When the handler accepts a valid credential, the resulting session can access the corresponding account.

The evidence supports two separate findings. A mismatch between request count and verification count establishes the limiter flaw. A protected response for Carlos’s account establishes the impact demonstrated by the lab.

## Payloads

The relevant input property is **credential cardinality**. The normal login contract calls for one credential pair per request. These cases describe defensive regression tests for that contract and the limiter.

| Test case | Expected secure behavior |
| --- | --- |
| One credential pair with an incorrect password | Perform one verification, record the failure, and grant no authenticated session. |
| Credential field has an unsupported type or represents multiple values | Reject the request before invoking password verification. |
| Repeated well-formed login failures | Enforce the configured attempt limit for the account and request source. |
| One valid credential pair within the allowed attempt budget | Authenticate the intended test account and apply any additional required factors. |

## Screenshots

<!-- Add a redacted Burp capture showing the normal JSON login request and response. -->
<!-- Add evidence of the protected account page or Solved badge if available. Redact credentials and session cookies. -->

## Root Cause

The login handler accepts a broader input shape than the interface requires, and the rate limiter assumes that one HTTP request equals one password check. Request validation fails to preserve that assumption. Accounting at the authentication layer would measure the credential checks directly.

## Impact

The flaw lets password guessing exceed the intended attempt budget. If a candidate matches, the application can grant access to the affected account. Password strength and MFA influence the likelihood and consequences of compromise. The limiter remains ineffective at bounding verification work until the application fixes the mismatch.

## Remediation

- **Enforce a strict login schema.** Require exactly one username and one password. Reject unsupported types and ambiguous input before reaching the authentication service.
- **Count credential checks at the verification boundary.** Make each check consume the relevant attempt budget regardless of which endpoint or transport invokes it.
- **Keep request-level throttling.** Use it to control traffic volume alongside limits that protect individual accounts and bound password-verification work.
- **Test both outcomes.** Assert that unsupported input performs zero password checks, ordinary failures consume the intended budget, and legitimate sign-ins still succeed.

## Key Takeaways

- An HTTP request and an authentication attempt are different units of work.
- Enforce the input contract before authentication so unexpected data cannot fan out into multiple checks.
- Verify what the backend counted and what access the resulting session gained.

## References

- [PortSwigger Web Security Academy — Broken brute-force protection, multiple credentials per request](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-multiple-credentials-per-request)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)