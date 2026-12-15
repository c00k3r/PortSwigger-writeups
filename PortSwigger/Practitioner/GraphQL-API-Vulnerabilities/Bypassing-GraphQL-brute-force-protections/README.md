# Bypassing GraphQL brute force protections

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

GraphQL API security / Insufficient login rate limiting

## Lab Objective

Demonstrate that the GraphQL login rate limiter undercounts authentication attempts. The lab’s success condition is to sign in as the simulated user `carlos`.

## Vulnerability Overview

The rate limiter counts incoming HTTP requests, while the GraphQL server can perform multiple authentication checks within a single request. As a result, the limiter can record fewer attempts than the authentication service actually performs. That gap weakens the protection against password guessing.

## Methodology

1. I captured an ordinary login submission in Burp Suite Proxy and replayed it unchanged in Repeater.
2. The response contained `data.login.success: false`, confirming that GraphQL selected and executed the login mutation and that the sign-in failed.
3. While testing edited requests, I encountered two distinct GraphQL errors. `Unknown operation named 'login'` indicated an operation-selection failure. The syntax error at line 1, column 1 indicated that the document could not be parsed. Both errors occurred before authentication.

## Exploitation Steps

The lab demonstrates that an HTTP request limit can leave the underlying credential checks undercounted. The final screenshot shows **Solved**, confirming that the lab accepted the sign-in as `carlos`.

## Payloads

The baseline sign-in returned HTTP `200 OK` with the following result. This excerpt contains only the field relevant to the authentication outcome.

```json
{
  "data": {
    "login": {
      "success": false
    }
  }
}
```

The HTTP status confirms that the server returned a response. The `success` field records the authentication outcome.

## Screenshots

<!-- Save the supplied solved screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/bypassing-graphql-brute-force-protections-solved.webp)

## Root Cause

The rate limit is enforced at the HTTP request boundary. The authentication service performs credential checks at a different boundary, and each check does not independently consume the rate-limit budget. This makes the request count an unreliable measure of login attempts.

## Remediation

- Enforce rate limits inside the authentication service so each credential check consumes the applicable budget, regardless of how the request reached it.
- Apply limits by account and by source. Retain endpoint-level limits to control overall traffic volume.
- Restrict authentication mutations to one execution per request where the API contract allows it.
- Add regression tests that verify the same throttling behavior when authentication attempts arrive in separate requests or within a single request.

## References

- [PortSwigger Web Security Academy — GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql)