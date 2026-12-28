# Password brute-force via password change

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Password guessing through an alternate endpoint / Information disclosure through validation errors

## Lab Objective

Demonstrate that a password-change endpoint can reveal whether a submitted current password is correct without completing the change. The lab’s success condition is to sign in as the simulated user `carlos` and access his **My account** page.

## Vulnerability Overview

The password-change form asks for the current password, a replacement password, and confirmation of that replacement. The server handles failures differently depending on which validation check fails first. One response reports that the current password is incorrect. Another reports an error with the proposed replacement, revealing that processing advanced beyond the current-password check.

The handler also accepts an account identifier from the client without effectively binding it to the signed-in user. That makes the response difference meaningful across accounts. The caller can learn something about another account’s password even though the attempted change never completes.

The earlier username enumeration labs exposed whether an account existed. This lab exposes whether a credential is correct for an account. It also shows why protections on the login endpoint need to extend to other features that verify passwords.

## Methodology

1. **Capture the legitimate change flow.** Inspect a routine password-change request for a disposable account in **Burp Suite → Proxy → HTTP history**. Identify how the request represents the signed-in session, the account being updated, and the fields used to authorize and perform the change.
2. **Trace account selection.** Determine whether the server derives the target account from authenticated session state. A client-supplied identifier should have no authority to select a different account for current-password verification.
3. **Compare rejected operations.** Record which check each error describes and whether the response reveals that a preceding check passed. Verify that the password remains unchanged after rejection.
4. **Review credential-check limits across endpoints.** Confirm that password verification in account settings is subject to an explicit attempt policy, alongside sign-in and any other flow that rechecks the current password.
5. **Verify account access independently.** A validation response can disclose credential correctness without authenticating the caller. Access to a protected page under Carlos’s identity establishes the lab’s final outcome.

## Exploitation Steps

PortSwigger’s scenario demonstrates a password-validity signal in the account settings flow. A rejected request can reveal whether the current-password check failed or whether the server proceeded to replacement-password validation. The lab combines that signal with weak account binding, making the password-change handler an alternate route for credential guessing.

The rejected password change demonstrates disclosure without a write. The subsequent sign-in and protected account page demonstrate the resulting account access.

## Payloads

The relevant evidence is the stage at which the application rejects the operation. The following cases describe defensive regression tests using disposable accounts.

| Controlled condition | Expected secure behavior |
| --- | --- |
| Valid change for the signed-in account | Verify the current password and commit the requested change. |
| Request selects an account other than the signed-in account | Reject before checking credentials for the other account. |
| Replacement fails validation | Reject without saving a new password or exposing unnecessary information about an earlier credential check. |
| Repeated failures during current-password verification | Enforce the applicable attempt policy and preserve the existing credential. |

## Screenshots

<!-- Add redacted Burp captures showing the different validation responses. -->
<!-- Add the protected account page or Solved badge if available. Redact passwords and session cookies. -->

## Root Cause

The handler lets client input influence which account’s password it verifies. Its errors then expose the outcome of that check through the validation stage reported to the caller. Together, these failures allow a password-change feature to disclose credential validity for an account outside the authenticated session.

## Impact

The lab demonstrates account compromise through a secondary password-verification path. In production, the likelihood of compromise depends on password strength, verification limits, and whether MFA is required at sign-in. The finding also means that reviewing login throttling alone can miss other endpoints where passwords are checked.

## Remediation

- **Bind the operation to the session.** Resolve the target account server-side and reject conflicting account identifiers before checking any password.
- **Validate replacement fields independently.** Where possible, check replacement format and confirmation before verifying the current password. Avoid errors that reveal unnecessary details about credential checks.
- **Protect all password-verification paths.** Apply appropriate attempt limits and monitoring to reauthentication and password changes as well as login.
- **Test authorization and state together.** Verify that cross-account requests are rejected before password verification, failed changes preserve the stored credential, and a legitimate password change still succeeds.

## Key Takeaways

- A rejected write can still disclose whether an earlier security check passed.
- Password-change endpoints need the same scrutiny as login endpoints because both verify credentials.
- Check account binding before evaluating password validity.

## References

- [PortSwigger Web Security Academy — Password brute-force via password change](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)
- [PortSwigger Web Security Academy — Vulnerabilities in other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)