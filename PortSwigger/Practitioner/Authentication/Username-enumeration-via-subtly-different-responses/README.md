# Username enumeration via subtly different responses

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Username enumeration / Information disclosure

## Lab Objective

Show that two apparently identical login failures disclose whether a username exists. The lab pairs that disclosure with predictable credentials. Its success condition is reaching the simulated user’s protected account page.

## Vulnerability Overview

The login form appears to return a generic error for both an unknown username and a known username with an incorrect password. Both messages contain the words `Invalid username or password`. The difference is in the final character. The unknown-username response ends with a period. The known-username response ends with a space in place of the period.

The previous lab exposed the same information through two visibly different error messages. Here, a quick visual review can miss the difference because trailing whitespace is hard to see in rendered HTML. The raw response still contains a consistent signal tied to account existence.

## Methodology

1. **Capture a failed-login baseline.** In **Burp Suite → Proxy → HTTP history**, inspect the response to an ordinary failed sign-in. Locate the error text in the raw response and note where it ends.
2. **Compare controlled failure cases.** For a defensive test, compare a known test account with an identifier known to be absent. Use the same incorrect password in both cases so that account existence is the variable being tested.
3. **Preserve the raw text.** Compare the error strings without trimming whitespace or normalizing punctuation. Display whitespace explicitly in your notes so the last character is visible.
4. **Verify authentication separately.** Confirm that both failed requests leave the caller unauthenticated. Reaching a protected account page is separate evidence that a later sign-in succeeded.

## Exploitation Steps

PortSwigger’s documented scenario shows that a caller can infer account existence from the final character of the login error. The response still denies authentication. The lab combines that information leak with predictable credentials, which makes the identified account more susceptible to password guessing.

The two findings have different evidence. The raw error strings establish username enumeration. Access to the protected account page establishes that authentication succeeded and satisfies the lab’s objective.

## Payloads

The relevant evidence is the raw error text. In the table, `␠` represents one trailing space.

| Controlled condition | Documented response text | Expected secure behavior |
| --- | --- | --- |
| Username does not exist | `Invalid username or password.` | Return the same generic error as for an incorrect password. |
| Username exists and the password is incorrect | `Invalid username or password␠` | Return the same generic error as for an unknown username, including punctuation and whitespace. |

## Screenshots

<!-- Add a redacted Burp capture or raw-text comparison that makes the trailing space visible. -->
<!-- Add the protected account page or Solved badge if available. -->

## Root Cause

The public login response depends on which internal authentication check failed. The application uses the same wording in both cases, but the formatting difference survives in the response body. The server needs to produce the same outward failure response whether the account lookup fails or the password check fails.

## Impact

The response difference exposes whether a username is registered. That can disclose service membership and narrow the set of accounts targeted for password guessing or credential stuffing. In this lab, predictable credentials increase the impact. In production, password strength, throttling, and MFA affect whether enumeration leads to account compromise.

## Remediation

- **Use a shared failure response.** Generate the status, headers, and response body through the same code path for unknown accounts and incorrect passwords.
- **Check the raw response.** Add regression tests for punctuation and whitespace, and review redirects, response size, and timing for other observable differences.
- **Throttle repeated failures consistently.** Apply protections across account identifiers and request sources without introducing different outward behavior for registered and unregistered users.
- **Verify legitimate access still works.** Confirm that valid credentials grant access and that both failure cases leave protected routes inaccessible.

## Key Takeaways

- A generic-looking error can still disclose account existence through a single character.
- Raw-response comparisons preserve details that browsers and text-processing tools can obscure.
- Evidence that an account exists and evidence that someone signed in to it support separate findings.

## References

- [PortSwigger Web Security Academy — Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)