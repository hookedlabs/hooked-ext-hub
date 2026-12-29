# AGENTS.md for Machines

This repository is the `hub` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The extension reaches these through `ctx` only (`server/core.js` here holds it):
`registerSessionSource`, `registerTokenVerifier`, `principalOf` / `isOwner`, the relay policy.

- hookedlabs/hooked: authentication (`server/auth.js`), the session sources
  (`server/sessionSources.js`), the routing of a request naming another machine's session
  (`server/remoteRoute.js`, `src/hooks.server.js`), the per-machine API `/n/<node>/api/…`
  (`server/machineProxy.js`), the `mise run hub-join` CLI (`scripts/hub/`), the Machines page
  (`desktop/src/hub.rs`) and the container image that bakes Machines and Node in (`Dockerfile`).
- hookedlabs/hooked-ext-node: the other end of the tunnel. **A protocol change needs both
  repositories**, and the tests need its clone (`HOOKED_EXT_NODE`).

## Where the design is

README.md is the design document: enrolment, `nodes.json`, direct mode, the tunnel protocol and its
guard, aggregation and routing, agent tools across machines, the journal. `CHE.md` covers the Eclipse
Che workspaces. Read the section you touch before changing it, and keep it true in the same PR.

## Rules and traps

- **Off by default** (`default: false`). Off: no page, 404 `extension_off`, no machine, no tool. A
  hooked whose settings still have the old `multiMachine` flag gets it switched on until its own
  switch is set (`multiMachineFromFlag` in hooked's `server/settings.js`).
- **`stop()` unregisters every session source.** `ownerOf(sessionId)` keeps the last known node of a
  session while it is offline, so a request fails as "machine unreachable", not "session not found".
- **Remote driving** follows the core flag `multiMachineDrive`: the cross route, the cross-node grant
  and the journal answer 404 while it is off.
- **Data never moved**: `nodes.json`, `che.json`, `che-workspaces.json` in hooked's data dir, where
  `hub-join` and earlier versions put them.
