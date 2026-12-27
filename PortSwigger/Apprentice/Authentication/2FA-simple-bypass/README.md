# 2FA simple bypass

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Authentication vulnerabilities / Two-factor authentication bypass / Incomplete session-state validation

## Lab Objective

Demonstrate that the application grants access to a protected account page before the second authentication factor has been verified. The lab supplies valid credentials for the simulated user `carlos`. Its success condition is reaching Carlos’s account page without completing the verification-code challenge.

## Vulnerability Overview

The login flow has two stages. After the server accepts the username and password, it prompts the user for a verification code delivered by email. The session at this point should represent a partially authenticated user with access limited to the verification flow.

The account page accepts that partially authenticated session. As a result, presenting the verification screen does not prevent access to protected account data. The browser can be waiting for a code while the server already treats the session as sufficient for an account page.

The earlier labs examined what failed logins reveal or how the server throttles them. Here, the first factor succeeds. The failure is that a protected route does not enforce completion of the second factor.

## Methodology

1. **Record a complete sign-in with the supplied test account.** Observe the password submission, the verification prompt, and the first protected page shown after a valid code is accepted.
2. **Map the transitions in Burp Suite.** In **Proxy → HTTP history**, compare the responses before and after code verification. Record redirects and any session-cookie changes. The presence of a cookie alone does not establish that the session is fully authenticated.
3. **Check access at each authentication state.** In a defensive regression test, compare a signed-out session, a session awaiting the code, and a fully verified session. Use the same protected resource to check what each state can access.
4. **Verify the returned content.** A `200 OK` could contain the verification page or another public response. Confirm which page was returned and whether it contains account-specific data.

## Exploitation Steps

The documented lab starts with valid first-factor credentials for Carlos. After accepting them, the application enters the verification stage. The protected account page nevertheless accepts the session before the code is submitted.

The evidence is the combination of a pending verification challenge and protected account content returned under that same session. The account page establishes the outcome. The verification prompt establishes that the second factor remained incomplete.

## Payloads

The relevant input is the session’s authentication state. The following table describes the comparison to capture or use in a regression test.

| Session state | Expected secure behavior |
| --- | --- |
| Signed out | Require sign-in before returning protected account content. |
| Password accepted, verification code pending | Allow the verification flow only. Withhold protected account content. |
| Password and verification code accepted | Allow access to account content authorized for the signed-in user. |

The lab fails the middle case. A session waiting for the second factor receives the protected page.

## Screenshots

<!-- Add a redacted Burp capture of the verification prompt and the protected account response. -->
<!-- Add the Solved badge if available. Redact session cookies and verification codes. -->

## Root Cause

The application fails to enforce completed 2FA at the protected route. The observed behavior is consistent with a route guard that recognizes the user after password verification but does not check whether the session has satisfied the second-factor requirement. The frontend controls the order of the screens, while the backend must enforce the prerequisite for access.

## Impact

Anyone who obtains a valid password for an affected account can gain access without the second factor. The lab demonstrates access to the account page. In production, the same session could reach other protected endpoints if they share the incomplete check.

## Remediation

- **Use a restricted pre-2FA session.** Give it access only to the endpoints needed to complete or cancel verification.
- **Enforce completed 2FA server-side.** Apply a shared session-state check to protected pages and API endpoints before returning account data or accepting changes.
- **Promote the session after successful verification.** Bind the challenge to the authenticated account and pending login attempt. Rotate the session identifier when granting full access.
- **Test each session state.** Verify that signed-out and pre-2FA sessions cannot read protected data or perform protected actions. Confirm that access works after successful verification.

## Key Takeaways

- Password verification and completed 2FA are distinct authentication states.
- A redirect to a verification screen establishes what the browser was shown. The protected route’s response establishes what the session can access.
- The strongest regression test checks access to the same protected resources before and after code verification.

## References

- [PortSwigger Web Security Academy — 2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
- [PortSwigger Web Security Academy — Vulnerabilities in multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)