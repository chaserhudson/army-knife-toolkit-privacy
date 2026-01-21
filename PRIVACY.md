# Privacy Policy (Army Knife Toolkit)

Effective date: 2026-01-21

## Summary

Army Knife Toolkit runs page tools only when you explicitly use the extension (popup buttons and/or context-menu items). It does not require an account and does not run a background tracker.

## Data the extension accesses

Depending on which tool you use on a given page, the extension may access:

- Page content (e.g., links, headings, selected text, visible DOM text/HTML) to perform extraction and export.
- Page metadata (e.g., title, URL, meta tags) for inspection/export.
- Cookies visible to the page (`document.cookie`) and localStorage (for the current site) when you use the “View Cookies” / “Local Storage” tools.

All access is limited to the page you are actively using at the time you invoke the tool.

## Data the extension stores

- Local settings (theme/reader preferences) in Chrome’s extension storage.

## Data sharing / network requests

Army Knife Toolkit does not send your browsing data to a developer-controlled server.

Some tools open third-party websites in a new tab at your request. When you use them, the opened site may receive the URL (and/or selected text) you chose to use:

- QR code generation opens `api.qrserver.com` with the current page URL encoded in the request.
- “Wayback Machine” opens `web.archive.org` with the current page URL.
- “Google Cache” opens Google’s cache URL with the current page URL.
- “Search Selection” opens `google.com` with the selected text.
- “Translate Page” opens `translate.google.com` with the current page URL.

## Analytics and tracking

No analytics SDKs are included. No tracking pixels are used.

## Contact

Provide a support contact in the Chrome Web Store listing for privacy questions.
