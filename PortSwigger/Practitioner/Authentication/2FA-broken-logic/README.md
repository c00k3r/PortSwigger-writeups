# 2FA broken logic

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Broken multi-factor authentication / Missing account binding

## Lab Objective

Demonstrate that the application can complete a two-factor login for an account whose password was never verified in that login attempt. The lab’s success condition is reaching the protected account page for the simulated user `carlos`.

## Vulnerability Overview

The application first verifies a username and password, then presents an email-based verification challenge. The password check establishes which account started the login. The second-factor check should use that same identity and verify a challenge issued for that specific attempt.

PortSwigger documents that the `POST /login2` verification request uses a client-controlled `verify` value to determine which account is being verified. The server lets that value influence account selection without reconciling it with the identity established by the password check. The verification code is still checked, but the two checks can apply to different accounts.

## Methodology

1. **Capture a legitimate sign-in.** In Burp Suite’s **Proxy → HTTP history**, identify the password submission, the verification request, and the first protected account response.
2. **Trace the account identity across stages.** Record which account passed the password check, which account the verification request refers to, and which account the final session can access.
3. **Check challenge binding.** In a defensive test with two disposable accounts, verify that a pending login for account A cannot issue or complete a verification challenge for account B.
4. **Verify the final identity.** Inspect the account details returned by a protected page. A redirect shows where the browser was sent. The protected response shows which account the server granted access to.

## Exploitation Steps

The documented lab scenario begins with a password check for one account. During second-factor verification, the application can select a different account. Completing verification in that context can produce a session for the second account even though its password was never checked during the attempt.

The decisive evidence is an identity mismatch between the first-factor login and the protected account page. The presence of a verification prompt or a successful redirect alone does not establish that mismatch.

## Payloads

The security-relevant input is the account selector in the verification request. The following cases capture the expected behavior for a defensive regression test.

| Pending login | Verification context | Expected secure behavior |
| --- | --- | --- |
| Password verified for account A | Valid challenge for A in the same login attempt | Complete sign-in as A. |
| Password verified for account A | Challenge associated with account B | Reject and grant no authenticated session. |
| Password verified for account A | Challenge for A from a separate login attempt | Reject and keep the current session restricted. |
| No completed password check | Verification request received | Reject and require the first factor. |

## Screenshots

<!-- Add redacted captures of the password and verification stages. Remove passwords, codes, and session cookies. -->
<!-- Add the protected account page or Solved badge if available. -->

## Root Cause

The second-factor handler derives the verification identity from client-controlled input without binding it to the account and session that passed the password check. This allows the account identity to change between the two authentication stages.

## Impact

The flaw can turn a valid first-factor login for one account into access to another account if the second account’s verification challenge is satisfied. Code expiration and attempt limits reduce the opportunity for guessing. Session binding prevents the identity switch itself.

## Remediation

- **Keep the first-factor identity in server-side state.** Use it when issuing and verifying the challenge.
- **Bind each challenge to the account and pending login.** Reject codes issued for another account or attempt. Enforce expiration, single use, and attempt limits.
- **Grant full access only after both checks pass in the same login attempt.** Rotate the session identifier when promoting a partially authenticated session.
- **Test mismatched identities.** Verify that an attempt started for account A cannot finish as account B and that a legitimate sign-in for A still succeeds.

## References

- [PortSwigger Web Security Academy — 2FA broken logic](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)
- [PortSwigger Web Security Academy — Vulnerabilities in multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)