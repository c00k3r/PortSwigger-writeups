# Authentication Bypass via Information Disclosure

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability Category
Authentication Bypass / Information Disclosure (CWE-200)

## Lab Objective
Exploit an information disclosure vulnerability to identify a custom HTTP header used by the application for IP-based access control, then use that information to bypass authentication and access the administrator interface.

## Vulnerability Overview
Applications sometimes implement access restrictions based on the client's IP address. However, instead of relying directly on the connection's source IP, applications may trust custom HTTP headers to determine the client's identity or location.

If the application uses an undocumented custom header for access control, discovering its name can be difficult without additional information.

HTTP methods such as `TRACE` can unintentionally disclose information about how the server processes incoming requests. If enabled, the method may reflect the original request, including headers, back to the client.

This information can expose security mechanisms that can subsequently be abused to bypass access restrictions.

## Exploitation

**Step 1:** Access the application and identify the administrator interface at `/admin`.

Attempting to access the administration interface directly does not provide access because the application restricts it based on the client's IP address.

**Step 2:** Use Burp Suite to investigate the server's supported HTTP methods.

Send a `TRACE` request to the application:

```http
TRACE / HTTP/1.1
Host: <LAB-ID>.web-security-academy.net
```

**Step 3:** Inspect the server's response.

The `TRACE` method reflects the incoming request, revealing an undocumented custom HTTP header:

```http
X-Custom-IP-Authorization
```

This discloses the header used by the application to determine whether a request originates from an authorized IP address.

**Step 4:** Exploit the discovered header.

Send a request to the administrator interface while supplying the custom header with the loopback IP address:

```http
GET /admin HTTP/1.1
Host: <LAB-ID>.web-security-academy.net
X-Custom-IP-Authorization: 127.0.0.1
```

The application trusts the supplied header and interprets the request as originating from the localhost address.

**Step 5:** Access the administrator interface.

With the IP-based restriction bypassed, the administrator interface becomes accessible.

**Step 6:** Complete the lab by performing the required administrative action through the interface.

## Why It Works
The application relies on a custom HTTP header to determine whether a user is accessing the administrator interface from an authorized IP address.

The `TRACE` method unintentionally reveals the custom header name, providing the information needed to exploit the access-control mechanism.

Since the application trusts the client-supplied `X-Custom-IP-Authorization` header without properly validating its origin, an attacker can manipulate its value to impersonate a localhost request.

This demonstrates how information disclosure can expose the implementation details of an authentication or access-control mechanism, making an otherwise impractical bypass possible.

## Impact
- **Authentication and access-control bypass:** Attackers may gain access to restricted administrative functionality.
- **Privilege escalation:** Unauthorized users may perform administrative operations.
- **Information disclosure:** HTTP method behaviour can expose internal implementation details and security mechanisms.
- **System compromise:** Exposed administrative functionality could allow further attacks against the application.

## Remediation
- Disable unnecessary HTTP methods, particularly `TRACE`, on production servers.
- Never trust client-supplied headers for security-sensitive IP-based access control without proper validation.
- Enforce access restrictions using trusted server-side connection information.
- Restrict administrative interfaces through properly configured network-level access controls.
- Avoid exposing internal implementation details through HTTP responses.
- Regularly audit supported HTTP methods and server configurations.

## Key Takeaways
- HTTP methods beyond `GET` and `POST` can introduce unexpected security risks.
- `TRACE` can disclose information about incoming HTTP requests.
- Custom HTTP headers should never be blindly trusted for access-control decisions.
- Information disclosure can provide the missing information required to exploit an authentication bypass.
- Understanding how an application implements access control is just as important as identifying its authentication mechanisms.

## Tools Used
- Burp Suite
- Burp Repeater
- Web browser

## Disclaimer
Educational lab writeup — only test systems you own or have permission to assess.