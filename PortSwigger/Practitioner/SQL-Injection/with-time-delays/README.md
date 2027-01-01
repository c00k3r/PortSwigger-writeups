# Blind SQL injection with time delays

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Blind SQL injection / Timing side channel

## Lab Objective

Demonstrate that input from a tracking cookie can alter a database query and delay the HTTP response. The lab is complete when the application exhibits the required 10-second delay.

## Vulnerability Overview

The application uses a tracking cookie for analytics. When a request arrives, the server includes the submitted cookie value in a SQL query. A browser may receive the cookie from the application, but the value that comes back in a later request is still client-controlled input.

The injection is **blind** because the application does not display the analytics query’s results. Instead, response timing reveals a side effect. The request handler waits for the database operation, so a delay in that operation can make an otherwise ordinary page response arrive later.

The previous Oracle labs showed database data in the storefront’s product results. Here, the observable change is elapsed time. The distinction is also useful when comparing this lab with blind OS command injection. In both cases the response is delayed, but the vulnerable execution layer here is the database.

## Methodology

1. **Establish the normal response time.** In **Burp Suite → Proxy → HTTP history**, inspect ordinary requests to the same page. Record several response times alongside the status and body to establish the usual variation.
2. **Trace the cookie to the query.** In a defensive review, follow the tracking value from request parsing into the analytics database call. Check whether the value is bound as data and whether the HTTP handler waits for the database operation to finish.
3. **Compare timing evidence.** Record the normal and delayed responses under comparable conditions. A single slow response may reflect application load, network variation, or a timeout. Database telemetry, where available, can show whether execution time increased at the query layer.
4. **Record the lab outcome separately.** The timing capture documents the observed delay. A **Solved** badge shows that PortSwigger accepted the result for that run.

## Exploitation Steps

PortSwigger’s scenario demonstrates that the tracking value can influence the analytics query enough to delay its completion. The HTTP response is delayed because the application waits for that query. The response body does not need to change for the delay to be observable.

The finding is unintended influence over query execution. The lab’s timing result does not establish that private rows were read or that database state changed.

## Payloads

The relevant input is the tracking cookie value. The following defensive regression cases check the query boundary without relying on a delay command.

| Test case | Expected secure behavior |
| --- | --- |
| Ordinary tracking value | The analytics lookup and page response complete normally. |
| Tracking value with unexpected characters | The handler treats it as a bound value or rejects it according to the cookie format. |
| Tracking cookie is absent | The application follows its documented analytics fallback and still serves the page. |
| Analytics query runs slowly | The configured timeout limits the effect on page delivery. |

## Screenshots

<!-- Add a Burp capture comparing ordinary and delayed response times. -->
<!-- Add the Solved badge if available. Redact cookie values and session identifiers. -->

## Root Cause

The analytics handler fails to keep the tracking cookie value separate from SQL syntax. Because the HTTP handler waits for the database query, changes in query execution time become visible to the caller. Parameter binding addresses the query flaw. Timeouts limit how long a slow query can hold the request open.

## Impact

The lab demonstrates that a caller can influence database execution and detect the effect through response timing. In production, the scope depends on the database account’s permissions and the surrounding query. Repeated slow operations can also tie up application or database resources.

## Remediation

- **Parameterize analytics queries.** Bind the tracking value through the database driver, just as you would bind a form field or URL parameter.
- **Validate the cookie format.** If tracking IDs have a fixed format or length, enforce that contract before querying.
- **Limit analytics database privileges.** Give the analytics process access only to the records it needs.
- **Bound the time spent on analytics.** Apply query timeouts and consider moving analytics off the page-response path where practical.
- **Verify the fix at the database boundary.** Confirm that ordinary tracking still works and that unexpected cookie values cannot change the SQL statement the driver executes.

## Key Takeaways

- Cookies are untrusted input when they return in a request.
- Blind SQL injection can affect response timing without returning query results.
- Compare timing against a baseline and use database telemetry to attribute the delay where possible.

## References

- [PortSwigger Web Security Academy — Blind SQL injection with time delays](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)
- [PortSwigger Web Security Academy — Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)