# Cross-Site Scripting: Reflected XSS into an Attribute with Angle Brackets HTML-Encoded

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Reflected Cross-Site Scripting (XSS) in a Quoted HTML Attribute (CWE-79)

## Lab Objective

Demonstrate that the blog's search term can change the attributes of an existing HTML element and cause JavaScript to execute. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The search page reflects the submitted term into the quoted `value` attribute of an input field so the previous search remains visible. The application HTML-encodes angle brackets, but it leaves the quotation mark that delimits the attribute unescaped.

The browser is already parsing an HTML tag when it reaches the reflected input. At that point, the quotation mark determines where the intended attribute value ends. If user-controlled text closes the value early, the browser can interpret subsequent text as additional attributes on the same element. This is why encoding angle brackets alone leaves the page vulnerable. The injected behavior attaches to an element the application already created.

## Exploitation

**Reflection context**

```html
<input value="[reflected search term]">
```

| Observation | What it establishes |
| --- | --- |
| An ordinary search marker appears inside the input's `value` attribute in the HTML response. | The server reflects the query into a quoted attribute. |
| Angle brackets are encoded, but the attribute's delimiter is left unescaped. | The encoding covers some HTML metacharacters while leaving the character that controls this attribute boundary. |
| The browser recognizes an unexpected event handler on the existing input. | Part of the reflected term has been parsed as a separate attribute. |
| The alert appears when the corresponding event fires. | The injected attribute can cause JavaScript execution. Simply rendering the element may leave the handler untriggered. |

**Why it works**

The HTML tokenizer treats a raw double quote as the end of a double-quoted attribute value. An encoded quote such as `&quot;` is processed as a character inside the value and does not close it. The server can therefore preserve quotation marks in the search box while preventing them from changing the structure of the tag.

The lab's observable trigger is a pointer event on the affected element. That interaction matters when confirming the result. An unexpected handler in the DOM establishes that the attribute boundary failed, while the alert confirms that the handler actually ran.

## Impact

- A request containing a crafted search term can return a page that executes script in the blog's origin when the triggering interaction occurs.
- Script running in that origin can read page content available to the visitor and make same-origin requests under the visitor's session. Server-side permissions determine which operations are available.
- The vulnerable value is reflected in the current response. The lab does not require storing a comment or modifying persistent application data.

## Remediation

- Use the template engine's automatic escaping for quoted HTML attributes. Ensure it encodes the quote character used as the delimiter, along with other HTML metacharacters required by that context.
- If client-side code populates the search field, assign the term through the input's `value` property so the browser receives it as a field value.
- Add a regression test with ordinary punctuation, including quotation marks, ampersands, and angle brackets. Check that the field displays the original text and that the browser creates only the expected attributes. Inspecting the DOM catches structural changes that a visual check of the field can miss.

## Key Takeaways

- The characters that matter depend on where the input is rendered. In a quoted attribute, the matching quote controls the value boundary.
- Attribute injection can add behavior to an existing element without creating a new element.
- Inspect the raw response to verify escaping and the parsed DOM to verify that the browser preserved the intended attribute structure.

## Tools Used

- Burp Suite Proxy and Repeater, as documented in the official walkthrough, to inspect the search request and response.
- A web browser to observe the interaction and DevTools to inspect the resulting input element.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)