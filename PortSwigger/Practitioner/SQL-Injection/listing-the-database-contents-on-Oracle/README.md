# SQL injection attack, listing the database contents on Oracle

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

SQL injection / UNION-based information disclosure / Credential exposure

## Lab Objective

Demonstrate that the product category filter can expose database metadata and records from outside the catalog. The lab’s success condition is obtaining the simulated administrator’s credentials and signing in as `administrator`.

## Vulnerability Overview

The storefront queries the database for products in the selected category and renders the returned rows on the page. The category filter is vulnerable to SQL injection, so the result can include rows from sources the catalog was never intended to display.

The lab exposes two kinds of information. Oracle’s metadata describes the tables and columns visible to the database account. The application’s user table holds the account records themselves. Metadata can reveal the structure of the credential store, while access to the user rows exposes its contents.

The product page renders the results in its normal layout. A row appearing in a product list does not establish that it came from a product table.

## Methodology

1. **Capture the catalog baseline.** In **Burp Suite → Proxy → HTTP history**, inspect a normal category request. Record which input controls filtering and which fields in the response display product data.
2. **Distinguish metadata from records.** Document table and column information separately from any account data. Each confirms a different level of disclosure.
3. **Trace database permissions.** In a defensive review, check how the category reaches the query and which tables the catalog’s database identity can read. A catalog service should have no reason to read the authentication store.
4. **Verify the impact separately.** A response containing account data establishes disclosure. Access to a protected page under the administrator’s identity establishes that the disclosed credential was usable. Redact credential values and session cookies in published evidence.

## Exploitation Steps

PortSwigger’s lab demonstrates a progression from database metadata disclosure to credential exposure. The vulnerable product query can return information that identifies the table and columns used for account records. The same response channel can expose values from those records in fields normally used to display products.

The final administrator sign-in confirms the practical impact. It is separate evidence from the catalog response and satisfies the lab’s completion criterion.

## Payloads

The security-relevant input is the category filter. These regression cases check the query boundary and the database permissions independently.

| Check | Expected secure behavior |
| --- | --- |
| Submit a legitimate category | Return only the corresponding catalog records. |
| Submit a category containing unexpected characters | Treat the value as data or reject it according to the input contract. |
| Inspect the catalog query implementation | Confirm that the category is bound as a parameter and the SQL structure remains fixed. |
| Review access from the catalog database role | Confirm that the role cannot read application credential records. |

## Screenshots

<!-- Add a normal product-filter response and redacted evidence of the unexpected data. -->
<!-- Add the protected administrator page or Solved badge if available. -->

## Root Cause

The application allows the category input to alter SQL structure. The database identity used for catalog queries also has access to user records. The first failure enables the query to return unintended data. The second determines which private records are within reach.

## Impact

The lab demonstrates credential disclosure and administrator account takeover. In production, the scope would depend on the database permissions and how the application stores passwords. Application passwords should be stored as salted password hashes, with authentication data isolated from catalog access.

## Remediation

- **Parameterize the product query.** Bind the category through the Oracle driver instead of building SQL from request input.
- **Separate catalog and authentication privileges.** Give the catalog service read access only to the product tables or views it needs.
- **Protect stored credentials.** Use a purpose-built password hashing function, and reset exposed credentials and revoke affected sessions when appropriate.
- **Test the data returned by the storefront.** Verify that ordinary filtering still works and that unexpected input cannot cause the page to return records outside the catalog.

## Key Takeaways

- Database metadata reveals structure. Reading private rows demonstrates a separate disclosure.
- The same storefront response can display data from different database sources.
- Parameter binding protects the query. Least-privilege access limits what a flawed query can expose.

## References

- [PortSwigger Web Security Academy — SQL injection attack, listing the database contents on Oracle](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-listing-database-contents-oracle)
- [PortSwigger Web Security Academy — Examining the database in SQL injection attacks](https://portswigger.net/web-security/sql-injection/examining-the-database)