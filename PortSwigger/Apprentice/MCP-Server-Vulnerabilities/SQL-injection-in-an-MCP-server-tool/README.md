# SQL injection in an MCP server tool

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Model Context Protocol (MCP) server vulnerabilities / SQL injection / Sensitive data exposure

## Lab Objective

Demonstrate that an MCP tool intended to list products can disclose data outside the product catalog. The lab’s success condition is obtaining the simulated administrator’s password and signing in as `administrator`.

## Vulnerability Overview

The shop exposes an MCP server at `/mcp` so AI assistants can browse the product catalog. Its `list_products` tool accepts a `category` argument and returns matching products. The tool is reachable through MCP’s JSON-RPC interface, so the security boundary applies to every caller that can invoke it.

The vulnerable handler passes the category value into a SQL query without keeping it separate from the query structure. As a result, data returned by the database can extend beyond the intended catalog query. The lab’s tool response formats those rows as product entries, even when the underlying values came from user records.

The injection occurs in the server-side tool implementation. An assistant can be one caller of that tool, but the model’s behavior does not determine whether the database treats the argument as executable SQL.

## Methodology

1. **Identify the tool’s intended contract.** Review the MCP tool listing and document the purpose of `list_products`, the expected category input, and the product fields it returns.
2. **Establish a normal catalog baseline.** Record what the tool returns for an ordinary category. Distinguish a successful HTTP exchange, a successful tool result, and the origin of the records inside that result.
3. **Trace the argument to the database.** In a defensive review, check whether the tool uses a bound query parameter or constructs SQL from the category text. Review the database identity separately to determine whether the catalog service can read authentication tables.
4. **Verify the evidence of disclosure.** A database error can indicate that input reached the query layer. The finding is stronger when the result contains data outside the tool’s documented catalog scope. Redact passwords and other secrets from the writeup.
5. **Record the lab outcome separately.** A tool response disclosing a credential establishes exposure. An authenticated administrator page or the **Solved** badge establishes the lab’s final outcome.

## Exploitation Steps

PortSwigger documents a UNION-based SQL injection in the catalog tool. The vulnerable query can return rows from the user table alongside the expected result shape. The tool then maps those values into its usual product fields. In the documented result, the administrator identifier appears as a product name and its password appears as a product description.

The response format is therefore misleading. Product-shaped JSON can contain data from a completely different table. The subsequent administrator sign-in establishes that the disclosed value was a usable credential.

## Payloads

The security-relevant input is the `category` argument. The following cases describe a defensive regression test with synthetic catalog and account records.

| Test case | Expected secure behavior |
| --- | --- |
| Known category | Return only products in that category. |
| Unknown category | Return an empty result or a documented validation error. |
| Category containing punctuation | Treat the value as data or reject it before querying. The SQL structure stays fixed. |
| Catalog database identity attempts to read authentication records | Deny access at the database permission boundary. |

## Screenshots

<!-- Add a capture of the tool schema and a normal catalog response. -->
<!-- Add redacted evidence of unexpected records and the Solved badge if available. Never publish the password. -->

## Root Cause

The MCP tool fails to separate untrusted arguments from SQL syntax. The database identity also has enough access for a catalog query to expose authentication records. Parameter binding prevents the input from changing the query. Database permissions limit what the tool can reach if another query flaw exists.

## Impact

The lab demonstrates administrator credential disclosure and account takeover. In production, the scope would depend on the permissions of the tool’s database identity and the privileges attached to any exposed accounts.

## Remediation

- **Parameterize the catalog query.** Bind the category as a value through the database driver. Avoid constructing SQL from tool arguments.
- **Validate the tool’s input server-side.** Enforce the declared type and any supported category constraints before querying. Keep parameter binding in place.
- **Use a least-privilege database role.** Give the catalog tool read access only to the product tables or views it needs. Keep authentication records outside that role’s permissions.
- **Test the tool directly.** Confirm that ordinary filters still work, unusual values cannot change query structure, and the catalog database role cannot access user credentials.
- **Rotate exposed credentials.** Revoke affected sessions where appropriate and review authentication records for subsequent use.

## Key Takeaways

- An MCP tool is an API entry point. Its server-side handler must enforce the same input and database controls as any other endpoint.
- A valid response schema does not establish that the returned data came from an authorized source.
- Parameter binding and least-privilege database access address different parts of the failure.

## References

- [PortSwigger Web Security Academy — SQL injection in an MCP server tool](https://portswigger.net/web-security/mcp/lab-sql-injection-in-an-mcp-tool)
- [PortSwigger Web Security Academy — SQL injection](https://portswigger.net/web-security/sql-injection)