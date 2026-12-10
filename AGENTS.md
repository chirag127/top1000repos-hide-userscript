# top1000repos-hide

Userscript for `https://top1000repos.com/*`. It labels the site's native hide
buttons and can sync hidden repository IDs through a secret GitHub Gist.
Sync is off by default. It is one file, `top1000repos-hide.user.js`, under MIT.

This repo is a submodule of the `userscripts` collection
(`scripts/top1000repos-hide/`). Commit and push here first, then update the
collection gitlink.

## Commands

Run from the repo root. There is no package.json, build step or linter.

Sync test (Node, offline, simulated GitHub transport):

```sh
node test_sync.cjs
```

```text
PASS: concurrent device merge, unhide, rehide, opt-out, validation, malformed-cloud preservation
```

Browser test (Python Playwright with Chromium):

```sh
python test_browser.py
```

```text
PASS: labels, preserved native click handler, untouched bookmark, dynamic rows
```

The collection repo validates userscript metadata with `pnpm run validate`.

## Constraints

- Bump `@version` in the metadata block for every user-visible change.
- Keep `@downloadURL` and `@updateURL` pointing at this repo's `main` branch.
- No floating launchers or unsolicited panels. Settings open only from the
  userscript manager menu (`Settings…`).
- Keep sync opt-in. Never create a Gist or upload data without confirmation.
- Accept only secret Gists. Never write the token into the Gist or logs.
- Each device writes only its own Gist file. Keep restore tombstones.
- Malformed or failed sync must never discard the local hidden list.
- Tests must not touch a real Gist. Live sync needs explicit user opt-in.

## Knowledge

Durable notes live in [okf/index.md](okf/index.md): architecture, commands
and design decisions.
