# User ID controlled by request parameter

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Broken access control / Insecure direct object reference (IDOR) / Horizontal privilege escalation

## Lab Objective

Demonstrate that the account page can disclose another user’s data when the server uses a request parameter to select the account without checking whether the signed-in user is allowed to view it. The lab’s success condition is submitting the API key for the simulated user `carlos`.

## Vulnerability Overview

The **My account** page receives an `id` parameter that identifies the account to display. The session identifies the signed-in user. These values serve different purposes: one identifies the caller, and the other identifies the requested record.

PortSwigger documents that the account page can return another user’s profile, including their API key. The server accepts an authenticated session and finds the requested account, but it fails to check whether that session can read the account.

The preceding profile-role lab changed **what the signed-in account could do** by modifying its role. This lab changes **whose data the account page returns** while the caller keeps the same identity and privileges.

## Methodology

1. **Capture the normal account view.** In **Burp Suite → Proxy → HTTP history**, review an ordinary visit to **My account**. Identify the session credential, the account selector, and the account-specific fields in the response.
2. **Trace the authorization decision.** Determine whether the server derives the account from the session or accepts a separate account identifier. If it accepts a separate identifier, verify that it checks the caller’s permission to read that specific record before rendering it.
3. **Test ownership with disposable accounts.** In a defensive regression test, verify that account A can read its own data and that a request for account B under A’s session returns no private fields. Inspect the response body alongside the status code.
4. **Document the disclosure.** Preserve evidence of the signed-in identity and the identity shown in the returned record. Redact the API key and session cookie. The **Solved** badge can document the final lab outcome.

## Exploitation Steps

The documented lab shows that the account page can return a record belonging to a different user while the caller’s session remains unchanged. The returned record contains Carlos’s API key. This establishes a confidentiality failure without any change to the caller’s role or the affected account’s settings.

The decisive evidence is the mismatch between the authenticated caller and the owner of the data in the response. An HTTP `200 OK` alone does not establish that another account’s data was disclosed.

## Payloads

The security-relevant input is the account identifier in the `id` parameter. These regression cases check the relationship between the session and the requested record.

| Session | Requested record | Expected secure behavior |
| --- | --- | --- |
| Signed in as account A | Account A | Return the fields A is allowed to see. |
| Signed in as account A | Account B | Deny access and return no private fields from B. |
| Signed in as account A | Record does not exist | Return a safe error without disclosing private data. |
| Signed out | Any private account record | Require sign-in before returning account data. |

## Screenshots

<!-- Add a redacted Burp comparison showing the signed-in identity and the returned account identity. -->
<!-- Add the Solved badge if available. Redact API keys and session cookies. -->

## Root Cause

The account handler uses a client-supplied identifier to look up a user record without enforcing object-level authorization. It verifies that the caller has a session, but it fails to verify that the caller has permission to read the selected record before returning it.

## Impact

The lab demonstrates disclosure of another user’s profile data and API key. In production, an exposed key could let someone perform API operations within that key’s scope until it expires or is revoked. The same authorization flaw could expose other private fields returned by the account page.

## Remediation

- **Derive self-service lookups from the session.** For a **My account** page, use the authenticated user’s ID from server-side session state.
- **Authorize every explicit account lookup.** Where support or administrative features need to select another user, enforce permission to read that specific account before returning its data.
- **Limit exposure of sensitive fields.** Keep API keys out of general profile responses. Revoke and rotate keys if they were disclosed.
- **Add a two-account regression test.** Verify that both users can access their own account and that neither can retrieve the other’s private data.

## Key Takeaways

- Authentication identifies the caller. Object-level authorization governs which records that caller can read.
- Predictable identifiers make records easier to locate. Opaque identifiers still require an authorization check.
- Verify disclosure by comparing the caller’s identity with the owner of the returned data.

## References

- [PortSwigger Web Security Academy — User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)