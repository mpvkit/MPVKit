# AGENTS.md

This file gives AI agents (and new contributors) the working rules for
this repository. Follow it before changing anything.

## What this repo is

MPVKit is a collection of build scripts that produce prebuilt
`libmpv` + FFmpeg xcframeworks for Apple platforms (macOS, iOS, tvOS,
visionOS, Mac Catalyst). The Swift package at the repo root
([Package.swift](Package.swift)) just re-exports those binary targets;
it contains no real source logic. Most of the work here is:

- `Sources/BuildScripts/XCFrameworkBuild/` — the Swift build driver
  (`main.swift` defines library versions, configure flags and class
  hierarchy; `base.swift` handles cloning, patching and building).
- `Sources/BuildScripts/patch/<library>/` — `git apply`-ed patches
  against upstream sources (numbered, applied in filename order).
- `.github/workflows/` — `build.yml` (release), `ci.yml` (build +
  simulator smoke tests), `check_version.yml`, `test.yml`.
- `Demo/` — runnable example apps (iOS / macOS / tvOS / visionOS).

Upstream components (mpv, FFmpeg, libass, gnutls, ...) are built from
separate `mpvkit/*-build` repositories; this repo orchestrates them
and publishes the resulting `Lib*.xcframework.zip` assets.

## Building

```bash
make build                                  # all platforms
make build platform=ios,macos               # subset
make build enable-gpl                       # GPL variant
make build version=1.1.2                    # release version override
make clean                                  # wipe .build/dist + swift reset
make help
```

`Package.swift` is **generated** by CI (`dist/release/Package.swift`
is copied over it and checksums are sed-replaced). Do not hand-edit
binary target URLs/checksums in `Package.swift` — change the version
in `Sources/BuildScripts/XCFrameworkBuild/main.swift` (`Library`
enum) and let the release workflow regenerate it.

## Versioning and releases

- Release versions come from the `version` input of
  `.github/workflows/build.yml` (default: normalized mpv version).
- Patch releases bump the last component (e.g. `1.1.0` → `1.1.1`).
- Releasing = dispatching **Build and Release** (`build.yml`) on
  `main`. It builds GPL then LGPL, rewrites `Package.swift`, commits
  it back as `chore: bump version to <version>`, and creates the
  GitHub Release with assets.
- The release body is: version lines (mpv/FFmpeg/libplacebo/MoltenVK)
  + a [changelogithub](https://github.com/antfu/changelogithub)
  section generated from Conventional Commits. Keep commit subjects
  Conventional (`fix(mpv): ...`, `ci: ...`, `chore: ...`) so the
  changelog stays meaningful.

## Patches to upstream

To change mpv/FFmpeg behaviour, prefer a numbered patch in
`Sources/BuildScripts/patch/<library>/NNNN-<slug>.patch` over editing
generated/build output. `base.swift` applies them with `git apply`
after cloning at the pinned `Library.version`. Verify a patch with:

```bash
git clone --depth 1 --branch <version> <upstream-url> /tmp/check
cd /tmp/check && git apply --check <patch> && git apply <patch>
```

Current libmpv patches:

| File | Purpose |
|---|---|
| `0001-player-add-moltenvk-context.patch` | MoltenVK/Vulkan context for Metal rendering |
| `0002-revert-build-static.patch` | swiftc frontend build tweak |
| `0003-enable-avfoundation-ao-tvos.patch` | AVFoundation audio output on (tv)OS |
| `0004-default-tls-verify-off.patch` | Restore pre-0.42 `tls-verify=false` default (GnuTLS has no system trust store in the Apple sandbox, so verifying always fails there) |

## Known gotchas (learned the hard way)

- **TLS / HTTPS on Apple platforms.** FFmpeg is built with GnuTLS
  only (`--enable-gnutls`; there is no OpenSSL/SecureTransport TLS
  backend in the shipped binaries, and never has been). GnuTLS in
  the cross-built xcframeworks has no usable system trust path in
  the sandbox, so with `tls-verify=true` every HTTPS peer fails
  verification. mpv 0.42 defaults `tls-verify=true` when
  `LIBAVFORMAT_VERSION_MAJOR >= 63` (FFmpeg n9+) — that is why
  1.1.0 broke tvOS HTTPS playback while 0.41.0 (mpv 0.41, default
  `false`) did not. Patch `0004` above restores the old default;
  apps that need verification must set `tls-verify=yes` plus
  `tls-ca-file` explicitly. Do **not** "fix" this by updating the
  manifest checksums to whatever was downloaded — first check
  whether the mismatch is a stale local SwiftPM cache (see below).
- **SwiftPM artifact cache.** Checksum-mismatch errors on
  `binaryTarget`s are usually a stale cache entry in
  `~/Library/Caches/org.swift.swiftpm/artifacts/` (keyed by URL;
  upstream asset replacements are invisible to it), not a bad
  manifest. Verify against a fresh download and the release's
  `*.xcframework.checksum.txt` before touching `Package.swift`.
- **libcurl is disabled on purpose.** mpv (`-Dlibcurl=disabled`) and
  FFmpeg (`--disable-libcurl`) both skip their libcurl backends to
  avoid autodetect linking the host system libcurl in
  cross-builds. Enabling them requires first building a
  SecureTransport-backed curl for every Apple target — the
  `NATIVE_CA` option only helps with that backend; an
  OpenSSL/GnuTLS-backed curl has the same sandbox trust problem.
- **simctl JSON format varies by Xcode.** Xcode 26.6 uses
  `isAvailable: true`; older versions used
  `availability: "(available)"`. Parse JSON and accept both —
  never scrape the text format, and never use gawk-isms
  (`match(str, re, array)`) which BSD awk does not support.
- **Plain `xcodebuild build` without `-destination` builds the
  device target** (`Release-appletvos`), which cannot run in a
  simulator. For simulator work always pass
  `-destination 'generic/platform=tvOS Simulator'` (or a concrete
  simulator) and check the product path under `*-appletvsimulator`.

## CI

- `ci.yml` builds all four Demo apps and runs a **tvOS Simulator
  HTTPS Smoke Test**: boots a tvOS simulator on the hosted runner,
  installs Demo-tvOS (Release, simulator destination), launches it
  (it auto-plays an HTTPS sample), waits, and asserts the screenshot
  is a real video frame (size gate) and the process is alive. This
  exists because runtime-only regressions (like the tls-verify
  flip) are invisible to compile-only CI.
- `ci.yml` has `concurrency: group: ci-<workflow>-<ref>` with
  `cancel-in-progress: true` — only the newest run for a ref runs;
  superseded runs are cancelled immediately. Do not trigger
  parallel duplicate runs expecting both to execute.
- `build.yml` (release): checkout uses `fetch-depth: 0` and the
  release body appends a changelogithub section (see above).
- Hosted macOS runners can occasionally fail with
  `The job was not acquired by Runner` — that is capacity, not your
  change; simply re-dispatch.

## Demos and local verification

Demos reference MPVKit by local path (`Demo/Demo-tvOS` →
`path = ../..`), so the repo `.build` cache and Xcode share one
SwiftPM artifact cache. To smoke-test a change locally:

```bash
swift package resolve
xcodebuild -project Demo/Demo-tvOS/Demo-tvOS.xcodeproj \
  -scheme Demo-tvOS -destination 'generic/platform=tvOS Simulator' \
  CODE_SIGNING_ALLOWED=NO build
xcrun simctl install <UDID> <path-to-Demo-tvOS.app>
xcrun simctl launch <UDID> com.mpvkit.Demo-tvOS
xcrun simctl io <UDID> screenshot /tmp/shot.png
```

A black screen with a spinner after ~10s means loading failed
(check the mpv log: look for `tls:` / `Failed to open` lines); a
colourful frame means playback works.

## Commit style

Conventional Commits are the norm (`fix(mpv): ...`, `ci: ...`,
`chore: ...`, `feat(audio): ...`). The release workflow commits
`Package.swift` bumps itself — don't fight it by hand-editing that
file in the same change.

## Out of scope reminders

- This repo is for learning `libmpv`/FFmpeg packaging and is not
  maintained frequently (see README). Production users are pointed
  at AetherEngine; match that scope when reviewing requests.
- Metal rendering relies on a patch-version mpv feature
  (MoltenVK context patch); HDR/desktop quirks there are expected,
  not regressions to chase without upstream context.
