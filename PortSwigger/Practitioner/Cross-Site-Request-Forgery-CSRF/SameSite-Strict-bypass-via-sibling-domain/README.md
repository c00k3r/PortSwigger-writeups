# SameSite Strict bypass via sibling domain

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-site WebSocket hijacking (CSWSH) / SameSite cookie restrictions / Reflected XSS

## Lab Objective

Demonstrate that script execution on a sibling domain can expose an authenticated user’s live-chat history. In this lab, the history contains plaintext login credentials. The success condition is signing in to the simulated victim’s account.

## Vulnerability Overview

The live-chat feature authenticates its WebSocket connection using the browser’s session cookie. The browser includes an `Origin` header in the handshake, but the chat server lacks an effective check that limits connections to the intended application origin.

This lab hinges on the distinction between **site** and **origin**. For example, `https://chat.example.com` and `https://account.example.com` share a scheme and registrable domain, so browsers treat them as same-site. Their hostnames differ, so they are separate origins. A `SameSite=Strict` cookie can therefore be eligible for a request to its own host that starts from a sibling origin. The sibling page does not need to read the cookie because the browser handles it when making the request.

PortSwigger documents reflected XSS on a sibling domain’s login page. That flaw provides script execution within the shared site. The chat server’s weak origin validation then allows the connection to expose messages belonging to the authenticated user.

## Methodology

1. **Establish the live-chat baseline.** Open chat with a lab account and use **Burp Suite → Proxy → HTTP history** to locate the WebSocket upgrade request. Record the requesting origin, whether the handshake carries a session cookie, and whether the server accepts the upgrade. Redact the session value.
2. **Separate the handshake from message access.** Review **WebSockets history** to distinguish the connection upgrade from the frames sent afterward. An accepted upgrade shows that the connection opened. Private messages in subsequent frames establish that the connection can access chat history.
3. **Map the site and origin boundaries.** Compare the schemes and hostnames of the chat application and the sibling application. Record why they share a site while remaining distinct origins. This explains why the cookie policy and the server’s origin policy need separate checks.
4. **Trace the sibling-domain weakness.** PortSwigger identifies reflected XSS in a login error on the sibling application. Record this as a separate finding from the WebSocket issue. The sibling flaw supplies script execution, while the chat server controls whether that script can establish a session-authenticated connection.
5. **Document the outcome.** The screenshot confirms PortSwigger marked the lab **Solved**. It does not preserve the individual handshake or frames. If adding Burp evidence, redact credentials and cookies while retaining the origin, handshake result, and message frames needed to explain the finding.

## Exploitation Steps

The documented chain begins with script execution on the vulnerable sibling application. Because that application shares a site with the chat application, the browser can attach the chat session cookie when opening a connection to the chat host.

The chat server accepts the connection despite the different origin and exposes authenticated message history. The history contains a plaintext credential, so the impact extends from private message disclosure to account compromise. The **Solved** badge confirms that the lab’s sign-in objective was met.

## Payloads

The security-relevant evidence is the relationship between the handshake origin, the browser’s session cookie, and the data returned after the upgrade.

| Evidence | What it establishes |
| --- | --- |
| `Origin` header in the WebSocket handshake | Which page initiated the connection. |
| Session cookie attached to the handshake | Whether the browser presented an authenticated session to the chat server. |
| Accepted connection upgrade | Whether the server allowed the connection to open. |
| Private history in WebSocket frames | Whether the connection exposed data belonging to the authenticated account. |

For a defensive regression test, place a synthetic message in a disposable account’s chat history. Verify that the approved application origin can read it and that an unapproved sibling origin is rejected before the server upgrades the connection.

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/samesite-strict-bypass-via-sibling-domain-solved.webp)

## Root Cause

The WebSocket server relies on cookie-based authentication without verifying that the browser page opening the connection belongs to an approved origin. `SameSite=Strict` applies at the site boundary, while the intended chat trust boundary is narrower. Reflected XSS on a sibling origin exposes that gap, and plaintext credentials in chat history increase the impact.

## Impact

The lab demonstrates disclosure of private chat history and subsequent account compromise. Even if the chat history contained no credentials, an unauthorized connection could still expose private conversations. The scope of further impact would depend on which actions the chat server allows after accepting the connection.

## Remediation

- **Validate the handshake origin.** Compare `Origin` against an explicit allowlist of trusted origins, including the scheme, hostname, and port. Reject unapproved browser origins before upgrading the connection.
- **Authorize access to chat history.** Check that the authenticated identity can access the requested conversation before sending any messages.
- **Fix reflected XSS on the sibling application.** Render login error text through context-appropriate output encoding so user input stays plain text.
- **Keep credentials out of chat transcripts.** Remove exposed credentials from retained messages and rotate affected credentials.
- **Test sibling-origin isolation.** Verify that legitimate chat connections still work and that an unapproved same-site origin cannot open an authenticated connection or receive private frames.

## Key Takeaways

- Sibling domains can be same-site and cross-origin at the same time.
- A WebSocket upgrade and the disclosure of private frames are separate pieces of evidence.
- Enforce origin checks at the handshake and authorization checks when delivering private chat data.

## References

- [PortSwigger Web Security Academy — SameSite Strict bypass via sibling domain](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-sibling-domain)
- [PortSwigger Web Security Academy — WebSocket vulnerabilities](https://portswigger.net/web-security/websockets)