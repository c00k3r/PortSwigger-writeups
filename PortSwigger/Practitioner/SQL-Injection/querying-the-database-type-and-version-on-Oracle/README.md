# SQL injection attack, querying the database type and version on Oracle

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

SQL injection / UNION-based information disclosure / Database fingerprinting

## Lab Objective

Demonstrate that the product category filter can expose database metadata. The lab is complete when the storefront displays the Oracle database version string in its response.

## Vulnerability Overview

The storefront uses a category filter to decide which products to display. The vulnerable handler allows the category input to alter the SQL query. Rows from an unintended data source can then reach the same rendering code that displays ordinary product results.

This is a **UNION-based SQL injection** lab. Oracle requires the combined query results to have the same number of columns and compatible types in corresponding positions. The application also has to display the field that carries the version text. A query can therefore execute successfully without showing the banner if the relevant field never reaches the page.

The Oracle-specific lesson is that SQL syntax and metadata sources vary by database engine. The underlying security flaw is common across engines: the application lets data from an HTTP request change the SQL statement it executes.

## Methodology

1. **Capture a normal category request.** In **Burp Suite → Proxy → HTTP history**, compare two ordinary category selections. Identify the input that changes and the parts of the response that contain product data.
2. **Separate database results from page rendering.** Document which returned fields the storefront displays as text. In a defensive code review, trace those fields from the database result through the template.
3. **Trace the filter into the database call.** Check whether the handler binds the category as a parameter or inserts it into the SQL text. Parameter binding should keep the statement structure fixed for every category value.
4. **Verify the disclosure.** The decisive evidence is the Oracle version banner appearing in the product response where ordinary catalog data would normally appear. A SQL error can reveal information about query processing, but it does not establish that the version banner was returned.

## Exploitation Steps

PortSwigger’s documented scenario shows that the vulnerable catalog query can include a database metadata row in its result. The application renders the version string as part of the storefront response. That visible banner establishes the lab outcome.

Keep the finding scoped to the evidence. The banner identifies the database engine and version. The lab does not establish that customer records were read or database state was changed.

## Payloads

The security-relevant input is the product category filter. A defensive regression test should cover both the normal filter and unexpected values.

| Test case | Expected secure behavior |
| --- | --- |
| Existing product category | Return only products in that category. |
| Unknown category | Return an empty result or a documented validation error. |
| Category containing punctuation | Treat the value as data or reject it under the documented input rules. |
| Unexpected database exception | Return a generic error and keep SQL diagnostics in protected logs. |

A parameterized Oracle query can express the intended filter using a bind variable. The application supplies `:category` separately through the database driver.

```sql
SELECT name, description
FROM products
WHERE category = :category
```

## Screenshots

<!-- Add a normal category response and a capture highlighting the Oracle version banner. -->
<!-- Add the Solved badge if available. Redact session cookies and unrelated private values. -->

## Root Cause

The category filter fails to keep user input separate from SQL syntax. The storefront renders the returned rows as catalog results, so data from an unintended query can appear in a normal-looking product response.

## Impact

An unauthenticated visitor can identify the deployed database engine and version. That information can guide further investigation. The broader impact of the injection depends on the permissions of the application’s database account and which results the storefront can return.

## Remediation

- **Bind the category as a parameter.** Use the Oracle driver’s parameter-binding interface for every user-controlled value.
- **Limit the catalog database account.** Grant access only to the tables or views required for catalog operations.
- **Keep database errors private.** Return concise client errors and retain detailed diagnostics in protected logs.
- **Test the returned data.** Confirm that valid categories still work and that unexpected input cannot change the query structure or return records outside the catalog.

## Key Takeaways

- A normal-looking product response can contain data from an unintended database source.
- Database compatibility and page rendering are separate conditions for visible disclosure.
- Parameter binding fixes the injection. Database permissions limit its potential impact.

## References

- [PortSwigger Web Security Academy — SQL injection attack, querying the database type and version on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)
- [PortSwigger Web Security Academy — Examining the database in SQL injection attacks](https://portswigger.net/web-security/sql-injection/examining-the-database)