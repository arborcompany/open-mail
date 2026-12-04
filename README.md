# open-mail

A one-file static page that hands a message link off to the Outlook or Apple Mail app on iPhone.

Some web views (sandboxed pages, embedded viewers) refuse to open app links such as `ms-outlook://` or `message://` directly. They do open ordinary `https://` links in the browser. This page bridges the two:

```
https://arborcompany.github.io/open-mail/#<app link>
```

- **Outlook:** `#ms-outlook://emails/message/open?restID=<URL-encoded Graph message id>`
- **Apple Mail:** `#message://%3C<URL-encoded Internet Message-ID without brackets>%3E`

## Privacy and safety

- The app link rides in the URL fragment (after `#`), which browsers never send to the server, so GitHub Pages never sees which message is opened.
- Only the two link shapes above are forwarded. Anything else shows "Nothing to open," so the page can't be used to redirect people to other sites.
- No analytics, no external requests, `no-referrer`, `noindex`.
- Callers may add a random `?n=<number>` so Safari loads a fresh page each time; it carries nothing about the message.

## Behavior

- Runs again on `hashchange` and back/forward cache restores, so a reused Safari tab still opens the new message.
- "Close this tab" calls `window.close()`. Safari usually refuses for tabs another app opened, so the page then says to swipe it away.

## Deploy

GitHub Pages from the `main` branch root. No build step.
