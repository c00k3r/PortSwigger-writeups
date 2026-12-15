# GraphQL Security Overview

GraphQL is a query language and execution model for APIs. A client specifies the fields it needs, and the server resolves those fields against a typed schema. A single GraphQL endpoint can expose public reads, authenticated account actions, and administrative operations. Each operation still needs its own access checks.

## How GraphQL Works

| Concept | What it does |
| --- | --- |
| Schema | Defines the types, fields, arguments, and operations the API exposes. |
| Query | Reads data from the API. |
| Mutation | Performs a state-changing action, such as updating an email address. |
| Resolver | Supplies the data for a field or performs the action associated with it. |
| Variables | Pass runtime values separately from the GraphQL document. |
| Aliases | Give fields different names in the response. A document can select the same field more than once under different aliases. |
| Introspection | Lets clients inspect the schema for available types, fields, and operations. |

For example, this query requests two fields from a public book catalog:

```graphql
query GetBook($id: ID!) {
  book(id: $id) {
    title
    author
  }
}
```

`GetBook` is the operation name, `book` is the field being resolved, and `$id` is a variable. If the HTTP request supplies an `operationName`, GraphQL uses it to select the named operation from the document.

## Vulnerabilities Covered

| Vulnerability | What goes wrong | What to enforce |
| --- | --- | --- |
| Broken object-level authorization | A public list hides private records, but a separate resolver returns them without checking the caller’s access. | Apply the same visibility policy across list, detail, and nested access paths. |
| Sensitive field exposure | A client can read credential data or other private fields that the interface never displays. | Remove secrets from client-facing types and authorize access to restricted fields. |
| Broken function-level authorization | A privileged mutation is callable by a user who lacks permission to perform the action. | Check the caller’s permission before the mutation changes state. |
| Insufficient login rate limiting | The rate limiter counts HTTP requests while the authentication service performs more credential checks than that count reflects. | Charge each credential check against the applicable rate-limit budget. |
| Cross-site request forgery (CSRF) | A browser can submit a state-changing request with the viewer’s session cookie, and the server accepts it without an effective CSRF check. | Validate CSRF tokens and request origins for cookie-authenticated mutations. |

A hidden endpoint or restricted introspection can reduce discoverability. Authorization still needs to run when the server resolves a protected field or executes a privileged mutation.

## Reading GraphQL Responses in Burp Suite

Start with a normal application action and inspect the request and response in **Proxy → HTTP history**. Identify the operation declaration, the `operationName` value if present, and the variables. Use an unchanged request in **Repeater** as a baseline.

Read the response body alongside the HTTP status. An HTTP `200 OK` can accompany a GraphQL error or an application-level failure. In the login lab, `Unknown operation named 'login'` indicated that GraphQL could not select the operation. The baseline response with `data.login.success: false` showed that the operation ran and the sign-in failed. For a mutation, check the resulting application state when assessing whether the action succeeded.

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [Accessing private GraphQL posts](lab-01-accessing-private-graphql-posts.md) | Apprentice | Enforce record visibility on every resolver that can return a private post. |
| [Accidental exposure of private GraphQL fields](lab-02-accidental-exposure-of-private-graphql-fields.md) | Practitioner | Keep authentication secrets out of public response types. |
| [Finding a hidden GraphQL endpoint](lab-03-finding-a-hidden-graphql-endpoint.md) | Practitioner | Authorize administrative operations even when the endpoint is undocumented. |
| [Bypassing GraphQL brute force protections](lab-04-bypassing-graphql-brute-force-protections.md) | Practitioner | Count credential checks at the authentication boundary. |
| [Performing CSRF exploits over GraphQL](lab-05-performing-csrf-exploits-over-graphql.md) | Practitioner | Verify the source of cookie-authenticated requests before changing account state. |

## References

- [PortSwigger Web Security Academy — GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql)
- [GraphQL — Learn](https://graphql.org/learn/)