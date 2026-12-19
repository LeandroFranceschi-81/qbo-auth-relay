# qbo-auth-relay

A single static page that finishes an OAuth sign-in for a QuickBooks Online MCP connector running on the user's own computer.

Intuit requires an HTTPS redirect URI for production apps and does not accept `http://localhost`. This page is registered as the app's redirect URI. When Intuit sends the browser here after a sign-in, the page immediately forwards the browser to the connector listening on that same computer:

```
http://localhost:8000/callback
```

What it does and does not do:

- The forwarding target is fixed. The page cannot be made to send the browser anywhere else.
- Only the four parameters Intuit defines (`code`, `state`, `realmId`, `error`) are passed on, re-encoded.
- There is no server, no cookie, no analytics, and no script, style or image from any other site (enforced by the page's Content-Security-Policy).
- Nothing is stored or logged. GitHub Pages serves the file; the page itself keeps nothing.
- The authorization code is single-use, expires within minutes, and cannot be exchanged for tokens without the app's client secret, which stays on the computer that started the sign-in. The connector also refuses any reply whose `state` does not match the value it issued for that sign-in.

Served at `https://leandrofranceschi-81.github.io/qbo-auth-relay/`.
