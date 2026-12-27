---
type: Architecture
description: Structure of top1000repos-hide.user.js and its Gist sync flow.
tags: [userscript, gist, sync]
generated: {by: claude-code, at: 2026-12-27}
reviewed: {at: 2026-12-27, status: current}
---

# Architecture

One file, `top1000repos-hide.user.js`, version 1.1.0, runs at document-idle on `https://top1000repos.com/*`.

## Labeling

- `enhance()` finds `ol > li` rows with a GitHub link and relabels native `🙈` buttons to `🙈 Hide repo` with an `aria-label`.
- A `MutationObserver` reruns it once per animation frame for dynamic rows.
- The native click handler is kept; the script does not hide rows itself.

## Sync

- Source of truth is the site's `localStorage` key `repo_id_blacklist`.
- Local state lives in `top1000repos.sync.v1`: device UUID, logical clock, per-ID events, last seen list.
- `capture()` runs every second under the Web Lock `top1000repos-sync` and records hide/restore events.
- `sync()` runs at startup and every 60 s when enabled. It reads the Gist, merges all `top1000repos-device-*.json` files, PATCHes only its own device file, writes the merged list back, and reloads if it changed.
- `merge()` keeps the higher clock; ties go to the greater device ID.
- `validate()` rejects bad versions or records; public Gists and truncated files stop sync.
- Config (`syncConfig`: enabled, token, gist) is stored with `GM_setValue` and edited in a dialog from the **Settings…** menu command.
