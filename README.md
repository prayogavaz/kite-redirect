# kite-redirect

Static HTTPS landing page used as the OAuth redirect URL for a
[Kite Connect](https://kite.trade/) app.

After Zerodha login, Kite redirects the browser here with
`?request_token=…&action=login&status=success` appended. The page parses
the query string and displays the `request_token` with a one-click copy
button — this is then pasted into the local `scripts/auth_kite.py` flow
of the [atrade](https://github.com/prayogavaz/automated-trading) project.

The page is fully client-side; the request_token never leaves the user's
browser.
