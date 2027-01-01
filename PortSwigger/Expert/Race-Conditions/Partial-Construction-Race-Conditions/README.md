# Race Conditions: Partial Construction Race Conditions

## Platform
PortSwigger Web Security Academy

## Difficulty
Expert

## Vulnerability Category
Race Condition — Partial Object Construction (CWE-362)

## Lab Objective
Exploit a race condition in the registration flow to bypass email verification entirely and register an account using an email address you don't own, then log in and delete `carlos`.

## Vulnerability Overview
Registration here happens in two steps: `POST /register` creates the user record and generates a confirmation token, then `POST /confirm?token=...` validates that token against the stored value to activate the account. The vulnerable assumption is that the token is *fully written to the database* before any confirmation request could possibly arrive referencing it.

In reality there's a **race window**: between the moment the server starts creating the user row and the moment the token column is actually populated, the token exists in a transient, uninitialized state (commonly `NULL`/empty in most languages' default object state, before the async DB write lands). If a confirmation request hits during that exact window, comparing an *empty* submitted token against an *empty* stored token can succeed — confirming an account nobody ever legitimately verified.

## Exploitation

**Step 1:** Register a new account normally and observe the flow sends a confirmation email you don't control — confirming token-based verification exists.

**Step 2:** Intercept the confirmation request's structure:

```http
POST /confirm?token=1 HTTP/2
Host: LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
```

Test submitting an **array** instead of a string for the token (`token[]=`) — many backends (PHP especially) will stringify an empty array as the literal string `Array`, and comparing it against an uninitialized/empty stored value can coincidentally match, depending on the comparison logic.

**Step 3:** The core exploit requires firing the registration request and a confirmation request (with `token[]=`) **simultaneously**, so the confirmation lands inside the brief window where the token column hasn't been written yet. Single HTTP requests sent normally (even back-to-back in Burp) are too slow and unreliable to land in this window — network jitter alone exceeds it.

**Step 4:** Use **Turbo Intruder**'s `race-single-packet-attack.py` template, which sends both requests within the same TCP packet/connection batch to eliminate network-latency variance entirely. Configure it with:
- The registration request (with a unique username/email per attempt, since repeats will fail)
- The confirmation request with `token[]=` for the same session cookie

Run the attack, sending many parallel attempts — since the race window is narrow, most attempts miss it, but a handful should land.

**Step 5:** Check responses for a successful confirmation (rather than "Invalid token"). A hit means the account was confirmed during the partial-construction window.

**Step 6:** Log in with the registered credentials, access the account, and confirm it has admin access (the lab's registration flow ties this account to admin privileges once verified).

**Step 7:** Delete `carlos` via the admin panel to solve the lab.

**Why it works:** The application never atomically "creates a fully-formed, confirmable user" — it creates a user row, *then* separately writes the token, with a gap in between. Racing a confirmation request into that gap exploits the object's transient, partially-constructed state rather than any flaw in the token-comparison logic itself.

## Impact
- Full authentication bypass — arbitrary account creation/takeover with zero knowledge of a real token
- Demonstrates that multi-step object creation (not just multi-step *transactions*) is a race-condition attack surface

## Remediation
- Perform user creation and token generation/storage as a single atomic database transaction — never leave a confirmable object in a usable state before it's fully initialized
- Validate confirmation tokens with strict type/format checks (reject non-string, array, or null token values outright) before any comparison logic runs
- Use row-level locking or unique constraints to prevent a record from being readable mid-construction

## Key Takeaways
- Race conditions aren't limited to "check-then-use" balance/inventory bugs — any multi-step object construction with a persisted intermediate state is a candidate
- Network-based timing alone (manual Repeater spam) is insufficient for tight windows — single-packet attack techniques (Turbo Intruder) are often mandatory at this difficulty level
- Type-juggling quirks (`token[]=` → `"Array"`) combined with a race window is a two-factor exploit — neither alone would work

## Tools Used
- Burp Suite (Proxy, Repeater, Turbo Intruder)

## Disclaimer
Educational lab writeup — only test systems you own or have permission to assess.