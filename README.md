# Bug: `expects_no_vary_search` ignored with `target_hint: "_blank"`

Prerender activation via Speculation Rules does not use `No-Vary-Search` matching when the navigation opens in a new tab (`target_hint: "_blank"`). The same rule works correctly for same-tab navigations.

## Repro

```
node server.js
# open http://localhost:3000
```

1. Click **"Open in same tab"** — target page shows **PRERENDER ACTIVATED** (correct)
2. Go back, click **"Open in new tab"** — target page shows **NOT PRERENDERED** (bug)

## Setup

- `index.html` — Two speculation rules, both prerendering `/target.html` with `expects_no_vary_search: params=("test")`. One rule has `target_hint: "_blank"`, the other does not.
- `target.html` — Shows prerender activation status and the `No-Vary-Search` response header.
- `server.js` — Serves files and sets `No-Vary-Search: params=("test")` on `target.html` responses.

## Expected

Both links should activate the prerender, since the URLs differ only in the `test` query parameter which is covered by `No-Vary-Search`.

## Actual

Only the same-tab navigation activates the prerender. The `target="_blank"` navigation loads fresh despite matching `No-Vary-Search` and `expects_no_vary_search` configuration.
