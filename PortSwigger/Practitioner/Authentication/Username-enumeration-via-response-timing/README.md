# Username enumeration via response timing

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Username enumeration / Timing side channel

## Lab Objective

Demonstrate that a failed login can reveal whether a username exists through the time the server takes to respond. The lab pairs this disclosure with predictable credentials. Its success condition is signing in to the simulated user’s account and reaching the protected account page.

## Vulnerability Overview

An application can return the same login error for an unknown username and an incorrect password while doing different work behind the scenes. For example, a handler may return immediately when an account lookup fails, while a failed login for an existing account continues through password verification. The extra processing can create an observable difference in response time.

The previous two labs exposed account existence through the response body. This lab exposes it through latency. A visual comparison of the login errors can therefore miss the leak.

The lab also blocks repeated invalid login attempts by IP address. A response from that protection follows a different code path, so its timing should be recorded separately from an ordinary authentication failure.

## Methodology

1. **Capture an ordinary failed login.** In **Burp Suite → Proxy → HTTP history**, identify the login response and note its status, body, and elapsed time.
2. **Define two controlled failure cases.** For a defensive test, use a known test account and an identifier known to be absent. Use the same incorrect password in both cases and keep the other request conditions consistent.
3. **Compare distributions.** A single slow response can be caused by network jitter or server load. Compare repeated observations, record the median and spread, and keep throttled responses out of the ordinary failure samples.
4. **Separate disclosure from access.** A repeatable timing difference supports the enumeration finding. A protected account page reached under the simulated user’s identity establishes successful authentication.

## Exploitation Steps

PortSwigger’s lab shows that login latency can disclose account existence even when the visible error offers little indication of which check failed. The timing leak narrows the uncertainty around the username. The lab’s predictable credentials make that disclosure consequential because the overall scenario ends in authenticated account access.

The timing comparison and the final account-page result are separate evidence. The first establishes what an unauthenticated caller can infer. The second establishes the impact demonstrated by the lab.

## Payloads

For a defensive regression test, use dummy credentials and record the response category along with the timing sample.

| Controlled case | What to record | Expected secure behavior |
| --- | --- | --- |
| Absent username and incorrect password | Generic error and elapsed time | The response behaves comparably to a failed login for an existing account. |
| Known test username and incorrect password | Generic error and elapsed time | The response exposes no reliable account-existence signal. |
| Request blocked by throttling | Block response and elapsed time | Throttling applies without revealing whether the submitted identifier exists. |

## Screenshots

<!-- Add a redacted timing comparison that labels normal failures and throttled responses separately. -->
<!-- Add the protected account page or Solved badge if available. -->

## Root Cause

The failed-login paths perform different amounts of work depending on the result of the account lookup. That difference is visible outside the server as response latency. A generic error message protects the response text, while comparable processing across failed-login paths addresses the timing leak.

## Impact

Username enumeration can disclose service membership and help focus password guessing or credential stuffing on registered accounts. Whether the leak leads to account takeover depends on other controls, including password strength, throttling, and MFA.

## Remediation

- **Make failed-login work comparable.** When a username is absent, verify the supplied password against a precomputed dummy hash using the same algorithm and cost as for ordinary accounts. Keep the outward failure response consistent.
- **Apply consistent throttling.** Track attempts by submitted identifier and request source. Verify that throttling behavior does not itself disclose whether an account exists.
- **Test timing under realistic conditions.** Compare repeated failures for known and absent test identities. Verify separately that valid credentials still work and that failed attempts never grant access to protected pages.

## Key Takeaways

- Identical error messages can conceal different server-side execution paths.
- A useful timing comparison shows a repeatable pattern across samples and accounts for throttling and ordinary latency variation.
- Account enumeration and successful authentication require separate evidence.

## References

- [PortSwigger Web Security Academy — Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)