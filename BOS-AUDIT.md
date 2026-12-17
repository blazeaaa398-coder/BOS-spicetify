# BOS audit — Spicetify Android patches fork

Fork: `blazeaaa398-coder/BOS-spicetify`, from `spicetify/morphe-patches`
`main` at `a4741a4` (one settings-UI commit past v1.4.0 `81dd475`).
Target: Spotify 9.2.4.2644, ARM64 (APKM), as upstream declares.
This is a source audit of the patch bundle and the extension code it injects
into Spotify. It is not a device test: the BOS build was built and tested by
GitHub Actions only, and has not been installed on a phone by the auditor.

## What the patches are

Upstream v1.4.0 has 8 patches. This fork ships 7:

1. Clean sharing links — strips `si`, `pi` and known `utm_*` parameters.
2. Theme colors — themes/custom colors, Marketplace themes.
3. Pin shortcuts on Home.
4. Spicetify extensions — Android ports of desktop extensions, each off
   until turned on (Trash Bin, Shuffle+, Hide podcasts, Random song, and
   about thirty more).
5. Hide Home and Browse ads — image/video brand-ad sections only.
6. Hide player ad cards — image brand-ad cards in Now Playing only.
7. Hide Premium tab — hides the tab only.

**Not Premium, and no audio-ad removal.** Nothing in the patch or extension
source touches subscription/entitlement state or suppresses audio ads; the
ad patches say so in their own descriptions, and the code matches.

## Cut: Local files from a server (entirely)

Removed, not merely deselected:

- the patch (`LocalServerPatch.kt`) and its ABI snapshot;
- the whole `localserver` extension package (WebDAV + Jellyfin clients,
  server index/cache, library rows, playback, artwork, file provider);
- `ServerFilesSettings`, `ServerMusicActivity`, `ArtworkLoader`;
- the settings-screen page, the `serverFiles` capability flag, and the
  startup scan in `PatchSettings`;
- its tests, the `VerifyLibraryDex` checker, the server cases in the
  artifact/failure checkers, and the standalone `dev-app/`.

Why: `ServerConfig` stored the WebDAV password and the Jellyfin session
token in plaintext `SharedPreferences` (`spicetify_local_server`,
`MODE_PRIVATE` — inside Spotify's sandbox, but unencrypted at rest, so a
backup, root, or another Spotify-process compromise exposes them). Also,
the settings patch merges the whole extension DEX (`extendWith
extensions/spotify.mpe`), so the server classes shipped in every patched
APK even when the patch was not selected; deleting the patch entry alone
would have left the code in place. After this cut no patch adds a manifest
component (the server file provider and browser activity are gone) and no
patch adds a permission.

Note: if a previous install ever saved server credentials, uninstalling or
clearing Spotify's data is what removes them; this fork never reads them.

## Marketplace: what was unsafe, and the fix

Upstream behaviour, verified in source:

- Opening the Marketplace auto-fetches GitHub search results, the
  Marketplace blacklist, every listed repository's `manifest.json`, and
  then every listed theme's `color.ini` (to drop unusable themes), plus
  preview images as rows are shown. Applying a theme additionally reads
  its include scripts and `user.css` as text — scripts are parsed with a
  regex for a `defImage` URL, never executed; there is no WebView, JS
  engine, dynamic class loading, or `eval` anywhere in the extension.
- But a manifest's `preview`, `schemes`, `usercss` and `include` values
  could be absolute URLs to **any** host over plain `http` too
  (`Marketplace.resolve` passed through anything starting with `http`),
  and a script/CSS could name a background image on any host. The shared
  downloader (`Marketplace.download`) checked neither scheme nor host and
  followed redirects by default. So merely opening the Marketplace could
  make Spotify issue GETs to arbitrary hosts a theme author chose —
  tracking pixels with the phone's IP, plain-HTTP requests, and requests
  to LAN addresses — and feed arbitrary bytes to the image decoder.
  No credentials were sent (only a fixed `User-Agent`), and size/deadline
  caps existed (8 MB, 60 s watchdog, decoded-image caps), which bounded
  but did not remove the exposure.

BOS fix, at the single choke point every such download passes through
(`Marketplace.download`, also used by the two public skip lists):

- HTTPS only; host allowlist: `api.github.com`,
  `raw.githubusercontent.com`, `api.phonkersbase.com` (Basify),
  `zoundhub.com` (AI Band Blocker) — the hosts fixed callers use;
- no userinfo, no non-default port, redirects disabled;
- a refused theme `color.ini` drops the theme from the list; a refused
  preview, script, stylesheet or background image is skipped and the
  theme's colors still apply.

Trade-off, accepted: a theme whose files are hosted off GitHub (image
hosts, jsDelivr, etc.) loses its preview/background or is not listed.
Galaxy V2 and normal GitHub-hosted themes are unaffected. Data-URI
backgrounds inside a `user.css` still work (the CSS itself is size-capped
and fetched from an allowlisted host).

## Other network surface (kept, by design)

- Spotify Web API (`api.spotify.com`): some extensions (Random song, link
  and info ports, Find duplicates, …) use the user's own Spotify access
  token, obtained from Spotify's core over its internal bridge. Upstream
  already checked the address prefix in one caller and never logged the
  token. BOS additionally checks scheme/host/userinfo/port inside
  `WebApi.blockingGet` — the one place the token is sent — and disables
  redirects there. Requests are paced (1/s, 429 backoff), GET-only,
  8 MB cap. Only extensions the user turns on make these calls, and the
  query is the track/artist being looked up.
- Basify and AI Band Blocker, when turned on, download public artist
  lists from the two allowlisted hosts above. Plain GETs of the whole
  list; nothing about the user or playback is sent.
- Link extensions (WikiFy, What It Means, YT Video, Image opener) open a
  browser/app intent on user tap, with the artist/track name in the
  search URL. Extended copy and Trash Bin export use the clipboard on
  user tap.
- Marketplace opening contacts GitHub (search + raw files) as described.
  That reveals the phone's IP and a fixed user-agent to GitHub, and which
  themes are applied is not reported anywhere.

No analytics/telemetry SDK, no crash reporting, no ads SDK in the
extension. The only "analytics" references are Spotify's own settings
navigation label, which the settings patch sets to `spicetify_settings`
for its row.

## Storage and permissions

All extension storage is app-private: `MODE_PRIVATE` SharedPreferences
(patch settings, extension switches and data, home pins, theme state,
trash list, stats), files in Spotify's files/no-backup/cache dirs
(marketplace cache, skip lists, theme background). No external storage,
no new permissions, no exported components after the cut. Extensions are
all off by default; the seven patches themselves are default-on in
Morphe, as upstream.

## Reflection and patch hooks

The extension and patches use reflection and obfuscated-class hooks into
Spotify 9.2.4.2644 (player bridge, cosmos router, settings screen, menus,
theme tables), pinned by ABI digest snapshots that refuse to patch a
different Spotify build. That is inherent to this kind of patch; it is
also why only the declared Spotify version is supported. No native code,
no `System.load`, no process execution (only `Runtime.exit` for the
offered restart, and `maxMemory` sizing).

## Build supply chain

- Gradle wrapper distribution is SHA-256-pinned and validated.
- Dependencies: Morphe patches plugin 1.3.4, morphe-patcher 1.14.1,
  smali at a pinned JitPack commit, Gson 2.14.0, RxJava 3.1.10 (compile
  only), JUnit/Robolectric for tests. Repositories: Gradle Plugin Portal,
  Google, MorpheApp GitHub Packages, JitPack.
- `npm ci` from the committed lockfile; the one git dependency
  (`@MorpheApp/changelog`) is pinned to a commit in the lockfile.
- BOS pins every GitHub Action in `check.yml`/`release.yml` to a commit
  SHA (upstream used mutable tags). Release still uses upstream's
  semantic-release flow and build-provenance attestation.
- Removed from the fork: the vendored `.agents/skills/apk-reverse`
  reverse-engineering skill (and `.claude` symlink) and the non-`main`
  upstream branches. Neither was part of the bundle, but neither belongs
  in a fork meant to be trusted and cloned.

## Caveats

- Not device-tested by the auditor. CI runs unit tests, lint, and the
  bundle build; patching a real Spotify APK and running it is the user's
  step. Keep the Morphe signing key: a patched APK has a different
  signature from stock Spotify, so installing it means uninstalling stock
  first (local data/downloads lost), and updates need the same key.
- Spotify can detect modified clients server-side; account risk is the
  user's, as with any Morphe patch. Nothing here tries to hide from
  Spotify's servers beyond not sending extra data.
- Upstream is young and fast-moving (v1.0.0–v1.4.0 in about two months,
  one Spotify version). Re-audit before taking upstream updates into this
  fork; do not merge upstream blindly, especially anything re-adding
  server files or new download hosts.
- The allowlist is a BOS policy choice: if a wanted theme is hosted
  elsewhere, the fix is to mirror its files to GitHub, not to widen the
  list casually.

## Second privacy pass (2026-12-17)

Spicetify extensions and Theme colors patches now default OFF (opt-in only); all other patch defaults unchanged.
