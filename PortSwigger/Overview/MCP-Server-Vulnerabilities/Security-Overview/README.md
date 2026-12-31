# MCP Server Vulnerabilities — Security Overview

**Platform** · PortSwigger Web Security Academy  
**Coverage** · Six lab writeups on tool inputs, authorization, authentication, session handling, and OAuth client registration

A Model Context Protocol (MCP) server exposes tools that clients can invoke to read data or perform actions. In this series, a shop’s MCP tools range from browsing the product catalog to updating account details and deleting users. Each operation creates a server-side security decision. The server must establish who is calling, check which tool and target the caller may access, and ensure the handler processes the arguments as data.

## How an MCP Tool Call Is Secured

| Boundary | Question to answer | Example |
| --- | --- | --- |
| **Authentication** | Which principal made this request? | Validate the API key or access token before establishing the caller’s identity. |
| **Session handling** | Which protocol session does the request belong to? | Associate the `Mcp-Session-Id` with the authenticated principal and reject a mismatch. |
| **Tool discovery** | Which tools should the client see? | Advertise customer tools to customers and staff tools to eligible staff. |
| **Tool invocation** | May this caller execute the operation on this target? | Check permission to update the specific account referenced by the call. |
| **Backend execution** | How does the handler use the arguments? | Bind a catalog filter as a SQL parameter and restrict the database role to product data. |
| **OAuth authorization** | Which client did the user approve, and what access did they grant? | Bind consent to the registered client ID and validate its callback destination separately. |

A tool listing is a view of the server’s capabilities. The execution path needs its own authorization checks. Likewise, a session identifier tells the server which protocol state to load. The server still needs to verify who is making the request.

## What the Labs Demonstrated

### Tool inputs can cross a database boundary

The SQL injection lab starts with a product filter and ends with administrator credential disclosure. The catalog tool passes untrusted input into SQL, and its database identity can read authentication records. The tool then formats the unexpected records as ordinary product results. This is why checking that a response matches the tool’s schema is insufficient to establish that the data came from an approved source.

Parameter binding protects query structure. Least-privilege database access limits the records a catalog tool can reach if a query flaw remains.

### Tool permissions and object permissions are separate

The hidden-tools lab demonstrates **broken function-level authorization**. The server omits a staff-only deletion tool from the customer’s tool list while allowing it to execute under a customer session.

The email-update lab demonstrates **broken object-level authorization**. A customer may legitimately use the tool to update their own email, but the server lets a client-supplied identifier select a different account. A secure handler checks permission for the action and the target before writing.

### Authentication has to hold across the request lifecycle

The fail-open lab distinguishes a missing credential from a credential the server cannot verify. A `401 Unauthorized` for a missing token exercises one branch. It leaves the fallback for failed verification untested.

The session-ID lab shifts the focus to follow-up requests. Authentication during initialization establishes who opened the session. Later requests must still be authenticated and checked against the session owner before the server applies that identity’s permissions.

### OAuth consent belongs to a specific client registration

Dynamic client registration allows a client to supply metadata such as a display name and a callback URI. In the OAuth lab, the authorization server reuses consent based on the display name, allowing a separate registration to inherit an earlier approval.

Consent and callback validation protect different decisions. Consent determines whether the user authorized this client. Callback validation determines where the authorization response may go. A callback can match the new client’s registration while the consent decision is still wrong.

## Assessment Methodology

1. **Capture an authorized baseline.** Record normal initialization, tool discovery, and a legitimate tool call. Identify the request credentials, session header, arguments, and expected result.
2. **Compare identities and targets.** Use disposable customer and staff accounts. Record the caller, requested operation, and target record separately so the evidence distinguishes role enforcement from ownership checks.
3. **Review failed authentication paths.** Verify that missing, invalid, and revoked credentials fail before dispatch. Check that a session belonging to a different principal cannot supply authority for the request.
4. **Trace the handler to its effects.** Identify the database or service that performs the operation. For reads, verify which records the tool returned. For writes, confirm the persisted account state. An HTTP success status alone establishes neither.
5. **Follow OAuth from registration through token use.** Check that consent is scoped to the correct client and that the MCP server verifies the token’s audience, scopes, and permissions for the requested action.

## Remediation Priorities

- **Authenticate protected requests and bind sessions to callers.** Reject unverifiable credentials and session ownership mismatches before tool dispatch.
- **Authorize the tool and its target.** Enforce permissions on every invocation. For sensitive operations, apply the same checks in the underlying service so they hold across entry points.
- **Validate arguments and constrain backend privileges.** Enforce the tool’s input schema, parameterize database queries, and grant each service identity only the access it needs.
- **Bind OAuth consent to the client ID.** Evaluate each registration independently and validate callback destinations against that registration.
- **Test outcomes as well as responses.** A denied call should disclose no private records and produce no state change. An authorized call should still complete successfully.

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [01 · SQL injection in an MCP server tool](lab-01-sql-injection-in-an-mcp-server-tool.md) | Apprentice | Keep tool arguments separate from SQL syntax and restrict database access. |
| [02 · MCP server hides tools without restricting them](lab-02-mcp-server-hides-tools-without-restricting-them.md) | Apprentice | Enforce staff permissions when the tool runs. |
| [03 · Broken access control in an MCP server tool](lab-03-broken-access-control-in-an-mcp-server-tool.md) | Apprentice | Authorize the specific account selected for an update. |
| [04 · MCP server authentication fails open](lab-04-mcp-server-authentication-fails-open.md) | Practitioner | Reject every credential-verification failure before dispatch. |
| [05 · MCP session ID used for authentication](lab-05-mcp-session-id-used-for-authentication.md) | Practitioner | Bind protocol sessions to independently authenticated callers. |
| [06 · MCP OAuth account takeover via dynamic client registration](lab-06-mcp-oauth-account-takeover-via-dynamic-client-registration.md) | Expert | Bind consent to the registered client ID. |

## References

- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [PortSwigger Web Security Academy — OAuth authentication vulnerabilities](https://portswigger.net/web-security/oauth)