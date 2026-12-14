# Accidental exposure of private GraphQL fields

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

GraphQL API security / Broken object property-level authorization

## Lab Objective

Demonstrate that the GraphQL API exposes administrator credentials. The lab is completed by signing in as the administrator and deleting the simulated user `carlos`.

## Vulnerability Overview

The GraphQL API exposes sensitive credential data through a user object. A client can request individual fields, so the fields displayed in the browser are only one part of what the API can return. The server must enforce access controls on both the user record and its sensitive properties.

In this lab, the exposed credential is usable for administrator authentication. A field-level data disclosure therefore leads to administrator account takeover.

## Methodology

- Review the application’s GraphQL traffic in Burp Suite and identify where user data crosses the API boundary.
- Compare the fields needed by the interface with the data the API can expose to the same caller.
- Assess the impact of credential disclosure by identifying which actions the affected account can perform.

## Exploitation Steps

The vulnerable API disclosed administrator credential data, which gave access to the lab’s admin panel. Deleting `carlos` fulfilled the lab’s success condition. The screenshot records the resulting **Solved** status.

## Payloads

The relevant evidence is the presence of a credential in a GraphQL response accessible to an unauthorized caller. The credential value is omitted from this writeup.

## Screenshots

<!-- Save the supplied screenshot at the path below before publishing. -->
![PortSwigger lab marked Solved](screenshots/accidental-exposure-of-private-graphql-fields-solved.webp)

## Root Cause

The API exposes a credential field through its GraphQL user type and returns the value without an effective field-level authorization check. Permission to read a user profile must not grant access to credential data. Authentication secrets should stay inside the authentication service and outside client-facing response types.

## Remediation

- Remove password fields and password hashes from client-facing GraphQL types. Return only the profile data each operation needs.
- Enforce object-level and field-level authorization in the server-side resolvers or service layer.
- Store passwords as salted hashes and verify them server-side. Rotate any credentials exposed by the API and invalidate affected sessions.
- Add regression tests that verify anonymous and low-privilege clients cannot retrieve credential data through any user lookup or nested relationship.

## References

- [PortSwigger Web Security Academy — Accidental exposure of private GraphQL fields](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure)