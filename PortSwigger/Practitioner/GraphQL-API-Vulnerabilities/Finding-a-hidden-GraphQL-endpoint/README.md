# Finding a hidden GraphQL endpoint

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

GraphQL API security / Broken function-level authorization

## Lab Objective

Identify the hidden GraphQL endpoint that handles user management and delete the simulated user `carlos`.

## Vulnerability Overview

The application’s normal pages do not reveal the GraphQL endpoint used for user management. The endpoint also restricts introspection, which is how GraphQL clients inspect the schema for available types and operations.

Neither control determines who can execute an administrative mutation. In this lab, the endpoint allows an unauthorized caller to perform a user deletion, turning API discovery into an unauthorized change to application state.

## Methodology

- Review the site in Burp Suite to understand which functionality is exposed through ordinary navigation.
- Inspect HTTP responses for signs that an API route is handled by GraphQL.
- Assess schema visibility and mutation authorization independently. Schema visibility controls what callers can discover, while mutation authorization controls what they can execute.

## Exploitation Steps

The lab demonstrates that a hidden GraphQL endpoint can still expose privileged user-management functionality. The security failure is confirmed when the API accepts an unauthorized operation that deletes `carlos`. The supplied screenshot records the resulting **Solved** status.

## Payloads

The relevant request was a GraphQL mutation for user deletion. The security-relevant outcome was the change to application state. A GraphQL response alone would provide weaker evidence than confirmation that the deletion took effect, because GraphQL can report operation errors in an HTTP `200 OK` response.

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/finding-a-hidden-graphql-endpoint-solved.webp)

## Root Cause

The server fails to enforce administrative permissions before the user-deletion mutation changes application state. Keeping the endpoint out of normal navigation and restricting introspection reduce discoverability. The mutation still requires a server-side authorization decision on every invocation.

## Remediation

- Require an authenticated administrator with explicit user-deletion permission before executing the mutation.
- Enforce the same authorization policy in the service layer so it applies across all entry points.
- Add regression tests that verify anonymous and low-privilege callers cannot delete users and that rejected requests leave account records intact.

## References

- [PortSwigger Web Security Academy — Finding a hidden GraphQL endpoint](https://portswigger.net/web-security/graphql/lab-graphql-find-the-endpoint)