# Authentication Vulnerabilities — Learning Path Introduction

**Platform** · PortSwigger Web Security Academy  
**Status** · In progress

I’m starting this learning path to understand how web applications establish a user’s identity and where that process can fail. I’ll cover the login form, multi-factor authentication, password recovery, and persistent sessions. For each lab, I’ll document the security assumption being tested, the evidence that confirms the issue, and how to fix it.

## Authentication, Authorization, and Sessions

| Concept | Question it answers | Example |
| --- | --- | --- |
| Authentication | Who is the user? | A login flow verifies a password and, where required, a second factor. |
| Session management | How does the server recognize the user on later requests? | A session cookie refers to server-side state established after login. |
| Authorization | What may this user do? | An account route checks whether the signed-in user can access the requested record. |

These controls work together. For example, a server can verify a password correctly and still create a security gap if it grants a fully authenticated session before the user completes MFA. Password reset is another route to control of an account, so its identity checks deserve the same scrutiny as the login form.

## Topics I’ll Cover

| Area | What I’ll look for | What a secure implementation enforces |
| --- | --- | --- |
| **Password-based login** | Differences in responses that reveal whether an account exists, and inconsistent limits on failed attempts. | Consistent outward responses and throttling that accounts for both the account and the request source. |
| **Multi-factor authentication** | Whether a session can reach protected pages before MFA is complete, and whether verification is tied to the correct user and login attempt. | Restricted pre-MFA sessions, bounded verification attempts, and server-side checks before granting full access. |
| **Password reset** | How the server validates reset tokens and associates them with an account. | Unpredictable, short-lived, single-use tokens bound to the intended account and reset purpose. |
| **Password change** | Whether an authenticated session alone is enough to change a password, and what happens to existing sessions afterward. | Appropriate reauthentication and an explicit policy for revoking existing sessions. |
| **Persistent login** | What a “remember me” cookie represents and how the application expires or revokes it. | High-entropy tokens with limited lifetimes and server-side revocation. |

## How I’ll Document Each Lab

1. **Capture a normal flow.** Use Burp Suite to record a legitimate login or account action. Note redirects, cookie changes, and the first response that grants access to a protected page.
2. **Map the session states.** Distinguish signed-out, partially authenticated, fully authenticated, and recovery states. Record what the server permits at each stage, including when the browser interface hides an action.
3. **Choose evidence that answers the question.** A login error can establish how the application responds to a failure. A cookie being issued shows that the server created or updated session state. Access to a protected page confirms what that session can actually do.
4. **Verify the impact.** Use the lab’s acceptance criteria and observable application state to confirm the result. Redact passwords, MFA codes, reset links, and session tokens from published captures.
5. **Tie the fix to the failure.** Identify the server-side check that was missing or applied too late. Describe a regression test that covers both the rejected case and the legitimate flow.

## Lab Writeups

<!-- Add each lab’s title, difficulty, relative link, and main takeaway as the series progresses. -->

## References

- [PortSwigger Web Security Academy — Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [PortSwigger Web Security Academy — Multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)
- [PortSwigger Web Security Academy — Other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)