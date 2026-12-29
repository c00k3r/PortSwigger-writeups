# Insecure direct object references

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Broken access control / Insecure direct object reference (IDOR) / Unauthorized file disclosure

## Lab Objective

Demonstrate that a live-chat transcript can be retrieved without authorization to read the underlying conversation. The lab’s success condition is signing in to the simulated user’s account using credentials exposed in a transcript.

## Vulnerability Overview

The **Live chat** feature lets users view a transcript of their conversation. PortSwigger documents that transcripts are stored as text files with sequentially numbered filenames. The filename in the download URL identifies the file the server should return.

The security boundary applies to the download itself. A user may be allowed to generate and read a transcript of their own chat. That permission does not extend to transcripts belonging to other users. In this lab, the server returns another conversation’s transcript without verifying that the requester is entitled to read it.

The earlier account-page labs used a request parameter to select a database record. Here, the filename selects a stored document. The same object-level authorization rule applies to both.

## Methodology

1. **Capture a legitimate transcript download.** Use the live-chat feature and inspect the normal **View transcript** request in **Burp Suite → Proxy → HTTP history**. Record the request URL and the response content type. Identify which part of the URL selects the document.
2. **Trace authorization to the file-serving layer.** Determine whether the download handler checks access to the conversation before returning its bytes. A check on the chat page or the transcript-generation feature only protects that part of the workflow.
3. **Verify isolation with disposable conversations.** For a defensive regression test, give two test conversations distinct synthetic markers. Confirm that each authorized requester receives their own transcript and that a request for the other transcript returns none of its content.
4. **Record disclosure and account access separately.** A transcript from another conversation establishes the file disclosure. Successful sign-in under the affected identity establishes the credential exposure’s consequence and the lab outcome.

## Exploitation Steps

The documented lab shows that the transcript feature serves a file belonging to another conversation when it should enforce an ownership check. The file contains a password in the chat text. The disclosure therefore goes beyond private conversation history and exposes a credential usable in the application’s sign-in flow.

The useful evidence is the returned transcript content and its association with a different conversation. A successful download status alone does not establish whose transcript was returned.

## Payloads

The security-relevant input is the transcript filename in the download URL. The following cases describe what a fixed implementation should enforce.

| Controlled case | Expected secure behavior |
| --- | --- |
| Requester downloads a transcript they are entitled to read | Return that transcript’s contents. |
| Requester selects a transcript from another conversation | Deny access and return none of the file bytes. |
| Requester has no valid session or conversation access | Require appropriate authentication or conversation proof before serving the file. |

## Screenshots

<!-- Add redacted Burp evidence showing the transcript request and response. -->
<!-- Redact passwords, session cookies, and private conversation text. Add the Solved badge if available. -->

## Root Cause

The download path treats a direct reference to a file as sufficient to return its contents. It fails to verify that the requester may access the conversation associated with that file. Sequential filenames make adjacent transcripts easy to locate, while the missing authorization check is what makes them readable.

## Impact

The lab demonstrates disclosure of a private chat transcript and subsequent account compromise. In production, the impact would depend on what the transcripts retain. Private conversations can contain personal information, internal support details, or credentials shared during troubleshooting.

## Remediation

- **Authorize every transcript download.** Resolve the file to its conversation and check the requester’s access before sending the response body.
- **Keep private transcripts outside the public static-file path.** Serve them through an authenticated download handler or another mechanism that enforces object-level access.
- **Use opaque references as an additional safeguard.** Random identifiers reduce accidental discovery. Keep the authorization check for every request.
- **Reduce sensitive transcript content.** Discourage password sharing in chat. Remove exposed credentials from retained transcripts and rotate them where necessary.
- **Test the response body on denial.** Verify that legitimate downloads still work and that unauthorized requests return no transcript content.

## Key Takeaways

- IDOR can affect file downloads as well as database-backed pages.
- Access to create or view one conversation does not grant access to another conversation’s export.
- Verify authorization where the protected file is served.

## References

- [PortSwigger Web Security Academy — Insecure direct object references lab](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references)
- [PortSwigger Web Security Academy — Insecure direct object references](https://portswigger.net/web-security/access-control/idor)