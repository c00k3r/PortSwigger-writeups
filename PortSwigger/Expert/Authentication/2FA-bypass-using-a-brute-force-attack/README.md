# 2FA bypass using a brute-force attack

## Platform

PortSwigger Web Security Academy

## Difficulty

Expert

## Vulnerability Category

Authentication vulnerabilities / Insufficient verification-code throttling / Two-factor authentication bypass

## Lab Objective

Demonstrate that a two-factor authentication flow can limit failures within one pending login while failing to limit them across successive attempts for the same account. The lab supplies valid first-factor credentials for the simulated user `carlos`. Its success condition is reaching his protected account page without access to the delivered verification code.

## Vulnerability Overview

The application verifies the password and then requires a second-factor code. After repeated incorrect submissions, it ends the pending login. That limits how many guesses can be made within one login flow, but it does not impose a durable limit on verification failures for the account.

An attacker who already knows the password can initiate another pending login. If the verification budget starts over each time, the account remains exposed to cumulative guessing. Issuing a new code limits the usefulness of guesses against an earlier challenge, but does not replace an account-level attempt limit.

In **2FA simple bypass**, the protected page was accessible while verification was pending. In **2FA broken logic**, the two checks could apply to different accounts. Here, the application requires a valid code for the account, but its attempt policy does not adequately protect that check.

## Methodology

1. **Capture a legitimate sign-in.** In **Burp Suite → Proxy → HTTP history**, identify the password submission, the code challenge, and the response that grants access after successful verification. Redact passwords, codes, and session identifiers.
2. **Record what happens when verification fails.** Distinguish an ordinary invalid-code response from the response that ends a pending login. A redirect back to sign-in shows that the current flow ended. It provides no evidence that the account’s failure history persisted.
3. **Review the lifetime of the attempt budget.** In a defensive test using a disposable account, verify whether the account’s failure history survives the end of a pending login, issuance of a new challenge, and a change of browser session. Use server-side counters or audit logs where available.
4. **Verify access independently.** Confirm that failed and abandoned challenges leave protected pages inaccessible. A protected response identifying Carlos establishes the lab’s final outcome.

## Exploitation Steps

PortSwigger’s documented scenario starts with a valid password but no access to the delivered second-factor code. The application rejects incorrect codes and terminates the pending login after repeated failures. The weakness lies in the scope of that enforcement. Terminating one login flow does not reliably limit the total verification attempts against the account.

The evidence for the limiter finding is the difference between **ending the current challenge** and **retaining its failure history**. The protected account page is separate evidence that the lab’s authentication objective was met.

## Payloads

The security-relevant inputs are the verification code and the pending authentication state. A defensive regression test can use synthetic codes and a disposable account.

| Controlled case | Expected secure behavior |
| --- | --- |
| Valid code for an eligible, pending login | Complete 2FA, consume the challenge, and grant access to the intended account. |
| Invalid code | Record the failure and keep protected resources inaccessible. |
| New challenge after earlier verification failures | Preserve the applicable account-level attempt budget. |
| Expired or superseded code | Reject the submission and grant no authenticated access. |
| Concurrent submissions near the attempt limit | Enforce the limit consistently across requests. |

## Screenshots

<!-- Add a redacted capture showing the verification prompt and the response that ends the pending login. -->
<!-- Add the protected account page or Solved badge if available. Redact codes and session identifiers. -->

## Root Cause

The application limits failures within a pending login but fails to enforce a durable verification budget across login attempts for the same account. Session termination restricts the current flow. Account-level throttling is needed to constrain cumulative guessing across flows.

## Impact

Someone who already has the account password may be able to defeat the additional protection provided by 2FA and obtain a fully authenticated session. In production, the likelihood depends on the code space, challenge lifetime, and effective verification limits. Password compromise is a prerequisite in this lab.

## Remediation

- **Track failures per account and per challenge.** Persist the account-level budget across new sessions, repeated password verification, and code reissuance. Use source-level limits as an additional control.
- **Enforce limits atomically.** Check and update the attempt budget in shared state before accepting further verification work, including concurrent submissions.
- **Bind and expire challenges.** Associate each code with the intended account and pending login, set a short expiry, and invalidate it after use or replacement.
- **Test the limit across login boundaries.** Verify that ending a pending login or issuing a replacement challenge leaves account-level protections effective. Confirm that legitimate users can still complete verification when policy permits.

## Key Takeaways

- A redirect to sign-in proves the pending flow ended. It does not reveal whether the server retained the account’s failure history.
- Challenge expiration and account-level throttling address different risks.
- Verify both the attempt budget and access to protected resources when testing 2FA.

## References

- [PortSwigger Web Security Academy — 2FA bypass using a brute-force attack](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack)
- [PortSwigger Web Security Academy — Vulnerabilities in multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)