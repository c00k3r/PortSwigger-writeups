# CSRF where token validation depends on token being present

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Conditional token validation

## Lab Objective

Demonstrate that the email-change operation can run without valid CSRF proof because the server treats the token as optional. The lab’s success condition is an email change on the simulated viewer’s account.

## Vulnerability Overview

The account form includes a CSRF token, and the server rejects an incorrect token when it receives one. That rejection can make the endpoint appear protected if testing covers only invalid token values.

The flaw is in how the server handles a missing token. Token validation runs only when the token field is present, so a request without the field can reach the email update. The session cookie still identifies the account to modify, but the server has skipped the check intended to protect that action from cross-site requests.

In the previous lab, the HTTP method determined whether validation ran. Here, token presence determines whether validation runs within the same email-change flow.

## Methodology

1. **Establish a valid baseline.** Submit an ordinary email update from the lab account and inspect the request in **Burp Suite → Proxy → HTTP history**. Identify the account action, the email value, and the token field. Record the stored email after the update.
2. **Check an invalid token.** For a controlled test on your own lab account, verify whether the server rejects an incorrect token before persisting an email change. This establishes that token validation exists on the normal path.
3. **Check the missing-token case separately.** Absence, an empty value, and an incorrect value are distinct inputs. Record whether each case is rejected and whether the email remains unchanged. The documented flaw concerns an absent field. The behavior of an empty value should be recorded only if tested.
4. **Verify the account state.** Compare the stored email before and after each test. An HTTP status or redirect can help interpret the response, but the persisted value establishes whether the write occurred.

## Exploitation Steps

The lab shows an email update reaching the account handler through a branch that skips CSRF validation. When the browser supplies the viewer’s authenticated session and the server accepts the request, the account handler applies the change to that viewer’s record.

The useful evidence is the difference between the rejected invalid-token case and the accepted missing-token case. A before-and-after account view can show the resulting state change. A **Solved** screenshot can record the lab outcome.

## Payloads

The security-relevant input is the state of the CSRF token field. The following matrix captures the expected comparison for the writeup and for a regression test.

| Token state | Documented lab behavior | Expected secure behavior |
| --- | --- | --- |
| Valid token for the current session | The normal update can succeed. | Allow the authorized update. |
| Present but invalid token | The request is rejected. | Reject and preserve the stored email. |
| Token field absent | The update can proceed without validation. | Reject and preserve the stored email. |
| Token field present with an empty value | Unverified for this writeup. | Reject and preserve the stored email. |

## Screenshots

<!-- Add a Burp comparison with cookies and tokens redacted. Include the account state or Solved badge if available. -->

## Root Cause

The server uses token presence to decide whether to validate CSRF proof. That permits execution to fall through to the email handler when the field is missing. For a cookie-authenticated state change, the handler should proceed only after the server confirms that the request carries a valid token bound to the current session.

## Impact

A successful CSRF request can change the viewer’s account email without their approval. The consequences depend on the application’s verification and recovery flows. If the application immediately uses the replacement address for password recovery or security notifications, those messages may be redirected.

## Remediation

- **Make valid CSRF proof mandatory.** Reject missing, empty, malformed, invalid, and session-mismatched tokens before processing the update.
- **Apply the check consistently.** Use shared server-side CSRF validation on every route that can perform the email change, and ensure alternate request formats cannot skip it.
- **Require verification of a new address.** Confirm the replacement address before using it for recovery or other security-sensitive messages.
- **Test both the response and the stored state.** Cover valid, invalid, missing, and empty tokens. Assert that rejected requests leave the stored email unchanged.

## Key Takeaways

- An invalid-token rejection confirms that a validator exists. Test missing fields to verify that the server requires validation.
- Missing, empty, and invalid values deserve separate test cases because request parsers can handle them differently.
- Verify the persisted account state when documenting whether an update succeeded.

## References

- [PortSwigger Web Security Academy — CSRF where token validation depends on token being present](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present)
- [PortSwigger Web Security Academy — Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation)