# Username enumeration via account lock

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Username enumeration / Information disclosure through account lockout

## Lab Objective

Demonstrate that a temporary lockout response reveals whether a submitted username belongs to an existing account. The lab pairs that disclosure with a guessable password. Its success condition is signing in to the simulated account and reaching its protected account page.

## Vulnerability Overview

The login endpoint can return an ordinary authentication error for both an unknown username and a registered username with an incorrect password. The difference emerges after repeated failures. A registered account can enter a temporary lockout state, which produces a distinct warning. An unknown username continues to receive the ordinary failure response.

The signal depends on **state across requests**. A comparison of the first failed attempt for each username can miss the leak entirely. PortSwigger’s walkthrough also notes that the lockout response is longer. Response length helps flag a difference, while the warning in the response body explains it.

The preceding IP-block lab exposed a counter that could be reset across accounts. This lab shows a different failure. The login endpoint exposes whether an account has a lockout state, revealing account existence to an unauthenticated caller.

## Methodology

1. **Capture the ordinary failure response.** Use **Burp Suite → Proxy → HTTP history** to inspect a failed login. Record the HTTP status, error text, and response length as a baseline.
2. **Compare equivalent failure histories.** In a defensive regression test, use a disposable registered account and a reserved identifier known to be absent. Compare the public responses before and after the configured throttling threshold. Keep both attempts unauthenticated throughout the comparison.
3. **Inspect the body behind any length difference.** Confirm that the extra content is a lockout warning. Dynamic page content can also change response size, so length alone is weaker evidence.
4. **Verify access separately.** A lockout warning supports the enumeration finding. A protected account page reached under the simulated user’s identity supports successful authentication.

## Exploitation Steps

The documented lab behavior exposes two public outcomes. Ordinary failures return a generic error. Once an existing account is temporarily locked, the application returns a distinct warning. That change reveals the username’s registration status before any password has been verified successfully.

The lab combines this disclosure with a guessable password. Document the lockout response as evidence of enumeration and the protected account page or **Solved** badge as evidence of the final outcome.

## Payloads

The relevant evidence is the transition from an ordinary login failure to a lockout warning. The comparison below uses test identifiers and omits credentials.

| Controlled condition | Documented lab behavior | Expected secure behavior |
| --- | --- | --- |
| Registered test account with an incorrect password before lockout | Ordinary login failure. | Return a generic failure response. |
| Registered test account in temporary lockout | A distinct warning beginning `You have made too many incorrect login attempts.` | Enforce throttling without exposing whether the identifier maps to an account. |
| Absent identifier with an equivalent failure history | Ordinary failure response continues. | Keep observable behavior comparable to the registered-account case. |

## Screenshots

<!-- Add redacted Burp captures showing the ordinary failure and the distinct lockout response. -->
<!-- Add the protected account page or Solved badge if available. -->

## Root Cause

The authentication endpoint exposes account-specific lockout state in a response available before authentication. The application can retain account-level throttling internally, but the public response reveals which identifiers were eligible to enter that state. Standardizing only the first failed-login response leaves the later disclosure intact.

## Impact

The lockout warning can disclose service membership and help focus password guessing or credential stuffing on registered accounts. There is also a separate availability concern in systems where unauthenticated failures can repeatedly lock a known account. Whether either issue leads to account compromise depends on password strength, MFA, and the rest of the login policy.

## Remediation

- **Align public failure responses across lockout states.** Keep the status, body, redirects, and any retry information consistent where differences would reveal account existence.
- **Preserve throttling internally.** Track submitted identifiers and request sources. Evaluate how registered and absent identifiers behave across repeated failures.
- **Limit lockout abuse.** Use bounded delays or temporary throttling with a recovery policy that avoids leaving an account indefinitely unavailable.
- **Test the entire state transition.** Compare known and absent test identifiers before, during, and after throttling. Confirm that protected pages remain inaccessible after failed attempts and that valid sign-in works when the policy permits it.

## Key Takeaways

- A generic first failure can still be followed by an account-specific disclosure.
- Test login defenses across multiple states, including throttling and recovery.
- Response length can point to an anomaly. The response body establishes what the application disclosed.

## References

- [PortSwigger Web Security Academy — Username enumeration via account lock](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)