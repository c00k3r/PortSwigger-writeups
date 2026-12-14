# Accessing private GraphQL posts

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

GraphQL API security / Broken access control

## Lab Objective

Find the hidden blog post’s secret password and submit it to complete the lab.

## Vulnerability Overview

The public blog listing omits a private post, but the GraphQL API exposes a way to retrieve individual posts. The server applies the visibility restriction to the listing without enforcing the same restriction when resolving a single post. The API also exposes a sensitive password field on the post object.

## Methodology

- Review the GraphQL traffic behind the public blog in Burp Suite Proxy.
- Compare the visibility rules applied to the public listing and individual post responses.
- Assess whether sensitive fields are subject to their own authorization checks.

## Exploitation Steps

At a high level, the lab demonstrates that an individual GraphQL response can disclose a private post and its secret even though the public listing hides the post. The supplied screenshot shows the lab marked **Solved**.

## Payloads

The relevant data was the private post’s password field in a GraphQL response. The password value is omitted from this writeup.

## Screenshots

<!-- Save the supplied solved screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/accessing-private-graphql-posts-solved.webp)

## Root Cause

The individual-post resolver fails to enforce object-level authorization before returning a private record. The password field is also exposed without an effective field-level access check. Filtering the public listing leaves other resolver paths to the same record available.

## Remediation

- Enforce the same post visibility policy across list and single-post resolvers.
- Keep password fields out of public GraphQL types. If the application needs a password check, validate it server-side without returning the stored value.
- Add authorization tests that confirm an unauthorized user cannot read a private post or its sensitive fields through any supported resolver.

## References

- [PortSwigger Web Security Academy — Accessing private GraphQL posts](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts)