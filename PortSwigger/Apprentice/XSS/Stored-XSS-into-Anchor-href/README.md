# Cross-Site Scripting: Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Stored Cross-Site Scripting (XSS) Through an Unvalidated Link Destination (CWE-79)

## Lab Objective

Demonstrate that a saved blog comment can cause JavaScript to execute when a reader clicks the comment author's name. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The comment form accepts an optional **Website** field. The blog saves that value with the comment and uses it as the `href` of the link around the author's name. The display name is the visible text, while the stored website value controls the destination.

The application HTML-encodes double quotes when rendering the destination. This protects the boundary of the quoted attribute, but the browser still interprets the completed `href` as a URL. The application fails to restrict the URL's scheme to one appropriate for a website link. A destination with script execution semantics can remain entirely inside the quoted attribute and still execute when clicked.

## Exploitation

**Relevant rendering context**

```html
<a href="[stored website value]">Comment author</a>
```

| Observation | What it establishes |
| --- | --- |
| A value submitted in the Website field appears in the author link on a later view of the post. | The application persists the value and uses it as a link destination. |
| Double quotes are encoded in the rendered attribute. | The application preserves the attribute boundary. The browser still interprets the resulting value as a URL. |
| The alert appears when the author's name is clicked. | Activating the saved destination causes JavaScript to run in the blog's origin. |

**Why it works**

The browser first parses the HTML and constructs the anchor. When a reader activates the link, the browser processes the destination according to its URL scheme. HTML encoding addresses the first step. The missing scheme validation affects the second.

This is a different failure from the reflected attribute lab, where an unescaped quote allows input to create an additional attribute. Here, the original anchor and its `href` remain intact. The stored destination itself is what the browser interprets unsafely.

## Impact

- One saved comment can expose multiple readers to the same vulnerable link. Readers reach it through the ordinary blog post and trigger it by clicking the author's name.
- JavaScript running in the blog's origin can read data available to the reader and make same-origin requests using their session. The application's authorization checks determine which actions are available.
- Removing the unsafe comment ends exposure from that record. The underlying rendering path still needs to validate author links to prevent new or previously stored values from creating the same behavior.

## Remediation

- Parse the website value as a URL and allow only absolute `http:` and `https:` destinations for author websites. Apply the policy to the parsed result so it reflects how the URL will be interpreted.
- Validate new submissions and enforce the same policy when rendering stored comments. If a saved value fails validation, display the author's name as plain text.
- Keep context-appropriate HTML attribute escaping when rendering an approved URL. URL validation and HTML escaping protect different boundaries.
- Add regression tests for an accepted HTTPS address, an unsupported scheme, a malformed address, and an invalid value already in storage. Reload the post after saving and verify whether the author's name renders as a link or plain text.

## Key Takeaways

- An `href` has two relevant contexts. HTML parsing determines where the attribute ends, and URL parsing determines what activating the link does.
- Stored XSS can require user interaction. In this lab, viewing the post renders the unsafe link and clicking the author name triggers execution.
- Test the complete data flow from comment submission to a later page view. Validation limited to new submissions leaves previously saved values in circulation.

## Tools Used

- Burp Suite Proxy and Repeater, as documented in the official walkthrough, to inspect the comment submission and the HTML returned for the post.
- Web browser and DevTools to inspect the author link and observe its behavior when activated.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-href-attribute-double-quotes-html-encoded)