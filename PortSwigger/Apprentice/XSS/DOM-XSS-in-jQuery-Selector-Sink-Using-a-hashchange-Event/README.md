# Cross-Site Scripting: DOM XSS in jQuery Selector Sink Using a `hashchange` Event

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

DOM-Based Cross-Site Scripting (XSS) Through a jQuery Selector Sink (CWE-79)

## Lab Objective

Demonstrate that the blog homepage's auto-scroll feature can execute JavaScript in the lab victim's browser. The lab uses a call to `print()` as proof of execution.

## Vulnerability Overview

The homepage uses the URL fragment, the part after `#`, to identify a blog post by its title. When the fragment changes, a `hashchange` handler reads it through `location.hash` and uses it in a jQuery `$()` expression. The intended behavior is to find the matching heading and scroll it into view.

The handler incorporates the decoded fragment into an expression that jQuery interprets. In the jQuery behavior used by this lab, `$()` can select existing elements or construct elements from HTML. The code assumes the fragment will remain ordinary title text, but the lab shows that it can change how jQuery interprets the expression and lead to script execution.

The fragment is available to JavaScript in the browser and is normally absent from the HTTP request for the page. The vulnerable data flow can therefore exist even when a server-side traffic capture shows an ordinary request for the homepage.

## Exploitation

**Source-to-sink flow**

```text
Source             location.hash
Intended input     Blog post title in the URL fragment
Trigger            Browser hashchange event
Sink               jQuery $() expression used to find a post heading
Proof of execution print() in the lab victim's browser
```

| Observation | What it establishes |
| --- | --- |
| Changing the fragment to a matching title scrolls to that post. | The fragment controls the heading lookup in the browser. |
| Changing the fragment on the loaded page invokes the lookup again. | The vulnerable code runs in response to an event. Initial page load alone may leave the handler untested. |
| The browser opens its print interface in the lab victim's session. | The input reached a script-execution path through the jQuery call. |

**Why it works**

The application builds a selector expression from data supplied in the URL. That gives the fragment influence over how jQuery parses the expression. The subsequent scroll operation explains why the lookup exists, but the unsafe interpretation has already happened by the time the code would scroll to a result.

The event is a separate part of the behavior. The previous `href` lab relies on activating an existing link. Here, changing the fragment runs a handler that passes the value into jQuery. A review needs to account for both the parser the data reaches and the event that causes the call.

## Impact

- Script can execute in a visitor's browser under the blog's origin when the vulnerable handler runs.
- The script can interact with page content and make same-origin requests using the visitor's session. The application's authorization checks determine which data and actions are available.
- Server access logs may show only the homepage request. They generally do not include the fragment that drove the client-side behavior.

## Remediation

- Select candidate headings with a fixed selector and compare the decoded fragment against each heading's `textContent` as plain text. Scroll only when a match exists.
- Consider stable post IDs for deep links. Use `getElementById()` for a direct ID lookup if the fragment maps directly to an element ID. Handle unknown IDs and malformed fragment encoding without throwing.
- Upgrade the legacy jQuery dependency, and remove the dynamic selector construction. Keeping untrusted title text out of the selector protects the feature independently of library parsing behavior.
- Add regression tests that change the fragment after the page loads. Include a valid title with punctuation, an unknown title, and harmless markup-like text. Verify that the valid title scrolls correctly and that none of the inputs creates unexpected elements.

## Key Takeaways

- A URL fragment is an untrusted client-side input even when it never reaches the server.
- APIs such as `$()` can interpret strings in multiple ways. A fixed selector followed by a literal text comparison keeps user input out of the expression.
- DOM XSS tests should reproduce the event that invokes the sink. In this lab, a fragment change is part of the vulnerable behavior.

## Tools Used

- Web browser and the Web Security Academy blog homepage.
- Browser DevTools **Sources** panel to trace the `hashchange` handler and inspect the value passed to jQuery.
- Web Security Academy's simulated victim environment for the lab's completion check.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event)