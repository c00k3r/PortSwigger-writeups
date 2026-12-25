# Broken brute-force protection, IP block

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Broken brute-force protection / Incorrect rate-limit reset logic

## Lab Objective

Demonstrate that an IP-based login limiter fails to retain failed-attempt history for the account being targeted. The lab’s success condition is signing in as the simulated user `carlos` and reaching the protected account page.

## Vulnerability Overview

The application temporarily blocks the source IP after three consecutive failed login attempts. That behavior shows that the limiter works for an uninterrupted sequence of failures. The weakness is in how it handles a successful login. A success resets the IP-wide failure counter, including failures associated with a different account.

The limiter therefore treats successful authentication to one account as evidence that earlier failures from the same IP no longer matter. That assumption is incorrect. A valid login establishes control of the account that signed in. It says nothing about earlier attempts against another account.

The previous labs examined information disclosed by individual login responses. This lab examines state carried across requests. A single response can look correct while the sequence exposes the flaw.

## Methodology

1. **Establish the block behavior.** Use disposable accounts to compare ordinary login failures with the temporary block response. In **Burp Suite → Proxy → HTTP history**, record the status, response body, and whether authentication was attempted.
2. **Map what the limiter counts.** Identify whether failure history is tracked by source IP, submitted account identifier, or both. Keep the source constant when comparing how activity for two test accounts affects the limiter.
3. **Check reset scope.** In a defensive regression test, give test account A recorded failures and verify that successful authentication to test account B does not clear A’s protection history.
4. **Verify authenticated access separately.** A changed limiter response establishes that the counter state changed. Access to a protected account page establishes that authentication succeeded.

## Exploitation Steps

The documented lab scenario shows that the IP block tracks consecutive failures rather than retaining an independent history for the account being tested. A legitimate login to a different account can clear that shared history. This weakens the limiter’s ability to constrain repeated password guesses against `carlos`.

The limiter flaw and the lab outcome require separate evidence. A cross-account counter reset demonstrates the flaw. A protected page reached under Carlos’s identity demonstrates the resulting account access.

## Payloads

The evidence is the limiter’s behavior across login events and account boundaries.

| Test condition | Documented behavior | Expected secure behavior |
| --- | --- | --- |
| Three consecutive failures from one source IP | The application temporarily blocks the IP. | Apply the configured source-level throttle. |
| Successful login to one account while another account has recorded failures from the same IP | The shared failure counter resets. | Preserve the other account’s failure history and keep source-level limits effective. |
| Valid credentials for an eligible test account | The login can succeed. | Grant the session without clearing protection state belonging to other accounts. |

## Screenshots

<!-- Add redacted Burp captures showing a normal failure and the temporary IP block. -->
<!-- Add counter evidence from disposable test accounts and the protected page or Solved badge if available. -->

## Root Cause

The application uses a single source-IP counter to represent consecutive login failures and clears it after successful authentication. Because the reset is scoped to the IP, it erases information about failures against accounts unrelated to the successful login. The scope of the reset is broader than the scope of the authentication result.

## Impact

The flaw makes the temporary block an unreliable limit on password guessing against a particular account. In production, the chance of account takeover depends on password strength, MFA, and any independent account-level protections. IP-only blocking can also affect legitimate users who share a network address.

## Remediation

- **Track failures at more than one level.** Use account-level throttling to protect individual accounts and source-level limits to control traffic volume.
- **Scope counter resets to the account that authenticated.** Preserve failure history for other accounts and let source-level budgets decay according to their own policy.
- **Avoid disclosing account existence through throttling.** Keep outward failure and throttle behavior consistent for registered and unregistered identifiers where possible.
- **Test mixed-account sequences.** Verify that successful authentication to account B does not weaken protection for account A. Also check that a legitimate user can sign in when the policy permits it.

## Key Takeaways

- A limiter’s threshold, scope, and reset conditions each need testing.
- Successful authentication to one account provides no evidence about failures against another account.
- Test sequences that cross account boundaries. A consecutive-failure test exercises only one part of the limiter.

## References

- [PortSwigger Web Security Academy — Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)