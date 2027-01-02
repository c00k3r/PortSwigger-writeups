# Cross-Site Scripting: DOM XSS in jQuery Anchor `href` Attribute Sink Using `location.search` Source

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

DOM-Based Cross-Site Scripting (XSS) Through an Unvalidated Link Destination (CWE-79)

## Lab Objective

Demonstrate that the **Back** link on the feedback page can execute JavaScript when clicked. The lab verifies execution by displaying the value of `document.cookie` in an alert.

## Vulnerability Overview

The feedback page uses the `returnPath` query parameter to determine where the **Back** link should take the user. Client-side code reads the parameter from `location.search`, selects the existing anchor with jQuery, and assigns the value to its `href` attribute.

An anchor's `href` is a URL interpreted by the browser. The page assumes the value represents a navigation destination, but it accepts the entire value without enforcing which URL schemes are allowed. When the browser activates the link, the scheme determines how it interprets the destination. A script-capable scheme can cause JavaScript to run in the feedback page's origin.

The jQuery selector simply locates the link. The security decision happens when the application assigns an untrusted URL to `href`.

## Exploitation

**Source-to-sink flow**

```text
Source      location.search
Parameter   returnPath
Sink        href attribute of an existing anchor
Trigger     Activation of the feedback page's Back link
```

| Observation | What it establishes |
| --- | --- |
| An ordinary return path appears in the Back link's `href` in the live DOM. | The query parameter controls the link destination. |
| The destination can use a scheme that the return link was never intended to support. | The application fails to enforce a navigation policy before assigning the URL. |
| The alert appears when the Back link is clicked. | Link activation causes the browser to interpret the destination and execute JavaScript. |

**Why it works**

The earlier `innerHTML` and `document.write()` labs depend on the browser parsing attacker-controlled data as markup. This lab works through the URL semantics of an attribute on an existing element. The anchor is already present, and the assigned value stays inside its `href`. HTML escaping therefore leaves the central problem intact. The application must validate what the browser will interpret the destination to mean.

The alert confirms access to `document.cookie` in the lab page's context. That property exposes cookies available to JavaScript. Cookies marked `HttpOnly` are excluded from its value.

## Impact

- A user can reach the feedback page with a modified return destination and trigger script execution by clicking a familiar navigation control.
- Script running in the page's origin can access data available to that page and make same-origin requests under the user's session. The server's authorization checks determine which actions can succeed.
- The result depends on link activation. A test that only loads the feedback page and checks for an alert can miss the behavior.

## Remediation

- Use a fixed Back destination if the workflow always returns users to the same page.
- If multiple destinations are required, prefer an allowlist of route names mapped to application paths. If the application accepts relative URLs, resolve each value against the application's origin, verify that the resolved URL uses HTTP or HTTPS and matches the expected origin, and check that its path is an allowed return destination before assigning it.
- Fall back to a known safe route when validation fails.
- Add regression tests for an allowed internal route, an external destination, an unsupported URL scheme, and malformed input. Verify both the resulting `href` and the navigation that occurs when the user clicks the link.

## Key Takeaways

- A DOM attribute can have security-sensitive behavior even when no new markup is parsed. The browser interprets `href` as a URL.
- Validate navigation destinations according to the link's intended purpose. For an internal Back link, the resolved origin and route matter as much as the scheme.
- Include the triggering interaction in the test. Here, page rendering sets the destination and clicking the link activates it.

## Tools Used

- Web browser and the lab's **Submit feedback** page.
- Browser DevTools **Elements** panel to inspect the live Back link and its `href` value.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink)