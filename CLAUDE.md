# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this is

Four Jellyfin plugins plus a Python subtitle worker, published as a plugin
catalogue that a Jellyfin server installs from. `README.md` is the Danish,
user-facing install guide — this file is the working context for an agent.

```
src/Jellyfin.Plugin.SubtitleGuard    288e2c30-9a8f-42f7-90a5-729528f5013a
src/Jellyfin.Plugin.SeerrRequests    23b52a27-7ca8-4923-9e3b-65889d3e98e8
src/Jellyfin.Plugin.HeroBar          e6e18d98-310f-4b9c-875a-5787cd570e6f
src/Jellyfin.Plugin.NewBadges        b3f2a6d4-7e1a-4c9b-9f3e-2d6a8c1e4f70
worker/subtitle-worker               Python worker, self-updating fleet
tests/                               Subtitle Guard only
manifest.json                        the catalogue users install from
```

## How the plugins actually work

Each plugin is a C# DLL **plus `Inject/inject.js` as an embedded resource**,
injected into `index.html` by the File Transformation plugin. Most behaviour
is therefore JavaScript running inside `jellyfin-web`, manipulating DOM this
repo does not own. Consequences:

- A change to `inject.js` needs a rebuild, a reinstall **and a Jellyfin
  restart**. Editing the file alone changes nothing on the server.
- Jellyfin does **not** execute inline `<script>` in plugin config pages on
  this server (confirmed live). All config-page wiring lives in `inject.js`
  instead — look for the field table (`['ElementId', 'ConfigProperty', 'type']`).

### Adding a setting touches four places

1. `Configuration/PluginConfiguration.cs` — property + default
2. `Configuration/configPage.html` — the input
3. `inject.js` — `DEFAULTS`
4. `inject.js` — the config field table, and the `flag()` / `clampInt()` loader

## Colours: never hardcode

Jellyfin themes hardcode their colours and skins (ElegantFin) override them
wholesale, so there are no CSS custom properties to read. Each plugin samples
the live page at runtime and sets its own `--seerr-*` / `--hb-*` / `--nb-*`
variables; the stylesheets are written entirely in those. Match this when
adding UI — a hardcoded colour will look wrong on someone else's skin.

The probe can run **before** the theme's stylesheet has applied (the skin
arrives via a CDN `@import`), in which case it reads the browser default.
Remember the last good reading rather than falling back blindly, and re-derive
a few times after load — see Hero Bar's `applyPalette` / `lastGoodAccent`.

## Releasing

1. Bump `<Version>` in the plugin's `.csproj`
2. `dotnet build -c Release`, zip the DLL, copy to the user's Downloads
3. **The user names the tag and uploads the release.** Do not assume a tag —
   ask, or wait to be told, then point the manifest at what actually exists.
4. Add the manifest entry: version, Danish changelog, `targetAbi`, `sourceUrl`,
   MD5 `checksum`, timestamp
5. Verify after upload (below)

**Tag convention: prefixed, always.** `subtitleguard-v2.2.0.0`,
`herobar-v2.5.1.0`, `newbadges-v2.10.0.0`, `seerrrequests-v2.8.0.0`. Plain
`vX.Y.Z` tags were used early on and collided repeatedly, because Subtitle
Guard already owned that range — several releases needed a `.1` suffix as a
workaround. The prefixes exist to prevent that; do not go back to plain tags.

### Verifying a release

Fetch `manifest.json` through the **GitHub API contents endpoint** (base64),
not `raw.githubusercontent.com`, which caches for ~5 minutes and will happily
serve a stale file you then "fix" incorrectly. For every plugin, download the
newest `sourceUrl` and check the MD5 matches the manifest. GitHub rejects the
default `Python-urllib` User-Agent on release-asset redirects with a 404 —
send a browser UA.

A release that is still a **draft** is invisible to the unauthenticated API.
"Not found" may mean "not published yet", not "not uploaded".

## Changelogs and commits

Changelogs in `manifest.json` are **Danish** and user-facing: what changed and
why, in plain language, not implementation detail.

Commit subjects are `<Plugin> <version>: <lowercase summary>`; manifest-only
commits are `Manifest: ...`. Bodies explain the root cause and the evidence,
not just the change.

## Verifying UI work

Do not claim a UI change works without evidence. Two approaches proven here:

- **Standalone harness.** Serve a page that fakes the Jellyfin DOM
  (`.page.homePage`, `.tabContent`, `.emby-tab-button`) plus `window.ApiClient`
  and a stubbed `fetch`, then load the real `inject.js` and drive it. This
  exercises the actually-shipped code, not a reimplementation.
- **The live server**, via browser tools.

Re-run the checks *after* refactors and dead-code removal, not just before — a
cleanup here once deleted live markup because the regex that matched CSS
strings also matched HTML strings (both are `'...' +` lines).

## Gotchas found the hard way

- Jellyfin keeps visited pages **mounted** (`display:none`), so always scope to
  the currently visible `.page.homePage`.
- Card clicks are driven from `data-id` by Jellyfin's own delegated handler.
  Rewriting an `href` does nothing — intercept in the **capture phase**.
- `isRecentlyAddedSection()` passes any `.verticalSection` without a `sectionN`
  class, which includes this repo's **own** injected Trending / Continue rows.
  Anything hung off it will apply there too.
- `homesections.js` calls `pause()` unguarded on every `.itemsContainer`.
  An injected container without a `pause()` method throws and silently kills
  the Favorites tab — this shipped undetected once.
- `Shows/NextUp` accepts a `seriesId` query parameter.
- To tell "a whole show was imported" from "an existing show gained an
  episode", compare the series' `DateCreated` with its newest episode's, and
  use a **signed** comparison: bulk imports routinely record the episode
  *before* the series row, so an absolute difference misclassifies them.

## Operational rules

- **Never restart Jellyfin, or any TrueNAS app.** The user does that and tells
  you when it is done; then verify.
- **Never interrupt playback.**
- Secrets (API keys, GitHub tokens) never go inline in a command. Read them
  from a file: `$(cat "$TOKFILE")`, `$(grep ... /opt/subtitle-worker/env)`.

## The worker

`worker/subtitle-worker/subtitle_worker.py` carries a `VERSION` constant and
runs on a small fleet that self-updates (`self-update.sh`,
`enable-autoupdate.sh`). Publishing is committing — the boxes pull. Diagnose
through its `/status`, `/history` and `/queue` endpoints rather than guessing;
failures there are otherwise silent.

## Known state

- **No CI.** Every build, zip, checksum and manifest edit is manual, which is
  where most release mistakes have come from.
- Tests cover Subtitle Guard only.
- Subtitle Guard's `.csproj` is at **3.1.0.0**, but the newest manifest entry
  is **2.2.0.0** and no 3.x GitHub release exists — 3.x is committed but
  unreleased. Confirm with the user before treating that as a bug.
