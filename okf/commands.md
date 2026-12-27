---
type: Reference
description: Test commands for the userscript with healthy output, verified 2026-12-27.
reviewed: {at: 2026-12-27, status: current}
tags: [tests, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repo root. There is no package.json or build step.

## Sync test (Node, offline)

```sh
node test_sync.cjs
```

```text
PASS: concurrent device merge, unhide, rehide, opt-out, validation, malformed-cloud preservation
```

## Browser test (Python Playwright with Chromium)

```sh
python test_browser.py
```

```text
PASS: labels, preserved native click handler, untouched bookmark, dynamic rows
```
