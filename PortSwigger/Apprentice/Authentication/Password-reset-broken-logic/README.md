# Password reset broken logic

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Authentication vulnerabilities / Broken password reset / Missing token validation and account binding

## Lab Objective

Demonstrate that the application can change an account’s password without validating recovery proof for that account. The lab’s success condition is to reset the simulated user `carlos`’s password and reach his **My account** page.

## Vulnerability Overview

The application sends a password reset link containing a temporary token. Opening the link leads to a form for setting a new password. That form also carries the username in a hidden field. Hidden fields are still client input, so the server must independently establish which account the reset authorizes.

PortSwigger documents that the final submission can change a password without a valid reset token. The handler also uses the submitted username to determine which account receives the new password. As a result, displaying the reset form and authorizing the password change are treated as separate steps, but the server fails to enforce recovery authorization at the step that matters.

A valid token should answer two questions at the point of the write. Does this request carry usable recovery proof? Which account does that proof authorize?

## Methodology

1. **Capture the legitimate recovery flow.** In **Burp Suite → Proxy → HTTP history**, identify the recovery request, the page opened from the email link, and the final form submission. Record the role of each request without publishing the reset link or token value.
2. **Trace account selection.** Determine whether the final handler gets the account from a validated server-side reset record or from a field supplied by the browser. A hidden username field is evidence of client input. The server’s behavior determines whether it trusts that input for the write.
3. **Check the final submission independently.** In a defensive regression test with disposable accounts, confirm that the password write requires valid recovery proof even when the reset form has already been opened. Test that proof issued for one account cannot authorize a change to another.
4. **Verify the persisted result.** A redirect or success message shows how the application responded. A subsequent sign-in confirms whether the credential changed and which account the new password belongs to.

## Exploitation Steps

The documented lab shows that the password-update handler accepts a request without establishing valid recovery proof for the account it modifies. It relies on an account identifier supplied by the client, making it possible for the password change to affect an account outside the authorized recovery context.

The unauthorized password change establishes the vulnerability’s effect. Successful sign-in and access to Carlos’s **My account** page establish the final lab outcome.

## Payloads

The security-relevant inputs are the reset proof and the account associated with the password change. The following cases describe what a fixed handler should enforce.

| Controlled condition | Expected secure behavior |
| --- | --- |
| Valid, unused reset proof for account A | Update account A and consume the proof. |
| Missing, invalid, or expired reset proof | Reject the request and leave the password unchanged. |
| Valid proof for account A with a conflicting account identifier | Reject the mismatch and leave both accounts unchanged. |
| Previously consumed reset proof | Reject the request and preserve the current password. |

## Screenshots

<!-- Add a redacted Burp capture of the reset form and final submission. -->
<!-- Add the protected account page or Solved badge if available. Redact passwords, reset links, tokens, and session cookies. -->

## Root Cause

The final password-update handler fails to validate recovery proof before writing the new credential. It also allows client input to determine which account receives the change. A secure handler should resolve the account from a validated reset record and consume that record as part of the successful update.

## Impact

An unauthorized reset can give someone control of the affected account and prevent the legitimate user from signing in with the previous password. In production, further impact depends on whether MFA remains required and how the application handles existing sessions after a reset.

## Remediation

- **Validate recovery proof at the point of the write.** Require a valid token on the final submission, even if the application checked it when displaying the form.
- **Bind the reset to one account.** Resolve the account from the validated reset record. Reject conflicting account identifiers supplied by the client.
- **Make tokens unpredictable, short-lived, and single-use.** Consume the token atomically with the password change so concurrent submissions cannot use it twice.
- **Apply the account recovery policy after the reset.** Notify the account owner and revoke existing sessions and persistent login credentials where appropriate.
- **Test both the response and account state.** Verify that a legitimate reset succeeds and that invalid, expired, reused, and wrong-account proof leaves the stored credential unchanged.

## Key Takeaways

- The final password write must enforce recovery authorization, even when an earlier step displayed a valid-looking reset form.
- Reset proof must authorize the specific account whose credential changes.
- A subsequent sign-in provides stronger evidence of a persisted password change than a success message alone.

## References

- [PortSwigger Web Security Academy — Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- [PortSwigger Web Security Academy — Vulnerabilities in other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)