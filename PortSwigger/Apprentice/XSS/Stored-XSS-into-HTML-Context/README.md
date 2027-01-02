# Cross-Site Scripting: Stored XSS into HTML Context with Nothing Encoded

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Stored Cross-Site Scripting (XSS) in HTML Element Content (CWE-79)

## Lab Objective

Demonstrate that a saved blog comment can cause JavaScript to execute when the associated post is viewed. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The blog saves submitted comments and includes them when it renders the associated post. The rendering code inserts the saved comment body directly into HTML element content without escaping characters that have meaning to the HTML parser.

The trust boundary is crossed when the comment is rendered. Storing a comment preserves its contents, but the application still needs to treat those contents as untrusted when it reads them back. In this lab, the browser receives part of the comment as document markup and can execute script in the blog's origin.

The key difference from the reflected XSS lab is where the input comes from when the page is viewed. In the reflected lab, it comes from the current search request. Here, it comes from a previously saved comment. A later visitor can encounter the result through the ordinary blog post URL.

## Exploitation

**Relevant input**

```text
Comment body: <user-supplied text persisted and rendered with the blog post>
```

| Stage | What the lab demonstrates |
| --- | --- |
| Comment submission | The comment body is supplied by a user and saved with the post. |
| Later post view | The server retrieves the comment and includes it in the page shown to readers. |
| HTML parsing | The browser interprets the unescaped content as part of the document. |
| Script execution | The alert appears when the post is viewed, showing that execution is tied to rendering the saved comment. |

**Why it works**

The page should render a comment body as text. A raw `<` can start an HTML element in this context, while `&lt;` produces a literal `<` in a text node. Escaping the comment at render time preserves what the author typed and prevents it from changing the document structure.

```html
<!-- A safely rendered comment displays the tag characters as text. -->
<p>&lt;strong&gt;Example comment&lt;/strong&gt;</p>
```

The meaningful proof is that execution occurs on a later view of the post. That connects the behavior to stored content rather than to the comment submission response.

## Impact

- A single saved comment can affect multiple visitors and trigger again on later page views while it remains published and the renderer remains vulnerable.
- Script running in the blog's origin can read content available to the viewing user and make same-origin requests using that user's session. Server-side permissions still govern which actions succeed.
- If an administrative or moderation view renders the same comment unsafely, a staff member's session could also be exposed. The lab demonstrates execution on the blog post page.

## Remediation

- Render plain-text comments with the template engine's HTML escaping enabled. For client-side rendering, use `textContent` or an equivalent text-only API.
- Apply the appropriate output encoding at each display location, including previews and moderation views. Booking the fix at the renderer also protects against comments saved before the fix.
- If the product intentionally supports formatted comments, sanitize the generated HTML with a maintained allowlist-based sanitizer before inserting it into the page.
- Add a regression test that saves a comment containing harmless markup, then opens the post in a fresh session. Verify that the markup appears as literal text and creates no unexpected DOM elements.

## Key Takeaways

- Saving content does not make it trustworthy. Treat stored user input as untrusted each time it is rendered.
- Stored XSS changes who can be affected. Readers can trigger the vulnerable rendering by opening an ordinary page that contains previously submitted content.
- Test the full lifecycle. A comment submission can succeed correctly while a later page view handles the saved comment unsafely.

## Tools Used

- Web browser and the lab's blog comment interface, as used in the official walkthrough.
- Browser developer tools can help compare the HTML response with the DOM created when the post is viewed.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)