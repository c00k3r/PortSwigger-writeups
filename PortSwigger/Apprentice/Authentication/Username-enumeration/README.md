# Username enumeration via different responses

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Authentication vulnerabilities / Username enumeration / Information disclosure

## Lab Objective

Demonstrate that a failed login can reveal whether a username belongs to an existing account. The lab’s success condition is to sign in to the simulated account and reach its account page. The lab pairs an account-existence leak with predictable credentials.

## Vulnerability Overview

The login endpoint returns distinguishable errors for two failed attempts. When the username is unknown, it reports `Invalid username`. When the username exists but the password is incorrect, it reports `Incorrect password`.

Both responses deny authentication, but the second reveals that the account exists. An unauthenticated caller can learn something about the account directory without knowing a valid password.

This lab uses a visible difference in response text. A defensive review should also consider HTTP status, redirect behavior, response size, and timing. Those are additional places an application might expose the same distinction, rather than separate findings established by this lab.

## Methodology

1. **Record the normal login flow.** Use Burp Suite’s **Proxy → HTTP history** to capture a login submission in the lab. Identify the response that carries the authentication error and note which page renders it.
2. **Compare two controlled failures.** In a defensive test, use one known test account and one identifier known to be absent. Keep both attempts unsuccessful. Compare the response body, status, and redirect behavior so that a visible difference can be attributed to account existence.
3. **Distinguish the leak from authentication.** An incorrect-password response can disclose that an account exists while the request remains unauthenticated. Evidence of authenticated access requires a separate check against a protected page.
4. **Record the outcome.** Preserve the contrasting error messages in a redacted Burp capture. A **Solved** badge or a protected account page reached under the simulated account documents the lab’s final outcome.

## Exploitation Steps

PortSwigger’s scenario shows how a response difference reduces uncertainty before a password is checked successfully. The login error identifies a registered account, and the lab’s predictable credentials make that information useful for further password guessing.

The first finding is **account enumeration**. The final lab outcome is **authenticated access**. A response that identifies a valid username supports the first finding. Access to the protected account page establishes the second.

## Payloads

The key evidence is the pair of login failure responses. A regression test only needs controlled test identities and dummy credentials.

| Controlled condition | Documented lab response | Expected secure response |
| --- | --- | --- |
| Username does not exist | `Invalid username` | Generic login failure. |
| Username exists and the password is wrong | `Incorrect password` | The same generic login failure. |
| Credentials are valid for the test account | Authentication succeeds. | Issue an authenticated session and allow access to the account page. |

## Screenshots

<!-- Add redacted Burp captures showing the two failed-login responses. -->
<!-- Add the protected account page or Solved badge if available. -->

## Root Cause

The login handler exposes internal authentication decisions through its public error messages. It distinguishes a failed account lookup from a failed password check in a way the caller can observe. Those details can help operators diagnose authentication problems, but they belong in protected logs.

## Impact

Username enumeration narrows the set of accounts that can be targeted for password guessing or credential stuffing. It can also disclose account membership by itself, which matters when registration with a service is sensitive. Whether enumeration leads to account takeover depends on other controls, including password strength, rate limiting, and MFA.

## Remediation

- **Return a generic failure message.** Use the same outward message for unknown usernames and incorrect passwords, such as `Invalid username or password`.
- **Align observable failure behavior.** Check that status codes, redirects, and response bodies do not reveal which authentication check failed. Review timing separately because a generic message alone cannot remove a timing difference.
- **Limit repeated attempts.** Apply throttling that accounts for both the submitted identifier and the request source. Monitor suspicious patterns without exposing account existence through different throttling messages.
- **Add regression coverage.** Compare failed attempts for a known test account and an absent identifier. Verify that both leave the caller unauthenticated and that valid credentials still work.

## Key Takeaways

- A failed login can disclose account existence even when it denies access.
- Compare equivalent failure cases to isolate the signal the application exposes.
- Keep evidence of enumeration separate from evidence of authenticated access.

## References

- [PortSwigger Web Security Academy — Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)