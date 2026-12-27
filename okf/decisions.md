---
type: Reference
description: Design decisions evident in the userscript code and comments.
reviewed: {at: 2026-12-27, status: current}
---

# Decisions

- One Gist file per device, so concurrent uploads never replace another device's data.
- Logical clocks with device-ID tie breaking instead of wall-clock time.
- Restore tombstones are kept, so unhides propagate.
- Only secret Gists are accepted; the UI warns that secret means unlisted, not private.
- Sync is off by default; Gist creation asks for confirmation.
- The token is stored only in the userscript manager, never in the Gist.
- Sync requires Web Locks; without them it is disabled to protect concurrent edits.
- The page reloads after imported changes because the site does not observe storage events.
- Bad or malformed data stops sync without discarding the local list.
