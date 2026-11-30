# Compatibility profile v1

`profiles/1.7.28.json` records the required models and external ML worker adapter for the v1.7.28 release. Its source contract is pinned to:

https://github.com/ente/ente/tree/bfa1572cb7f400fb28209f40f34b3c8debb73ed3

- `desktop/electron-builder.yml`: package matrix, native-resource staging and universal macOS packaging.
- `desktop/src/main/services/ml-native.ts`: platform-specific native addon and ONNX Runtime paths.
- `desktop/src/main/services/ml-worker.ts`: the existing Comlink methods, initialization and model downloads.
- `rust/crates/ml/src/assets.rs`: 11 model/vocabulary files, storage keys, sizes and SHA-256 hashes.
- `rust/bindings/napi/photos/src/lib.rs`: inference result fields and execution-provider reporting.

The installed macOS ZIP was also inspected to verify the actual ASAR and resource paths. Required platform paths remain independent of the observed file inventory so an omitted executable cannot disappear from the expectations.

## Test inputs

Fixtures are downloaded before network isolation, with pinned URLs, hashes and sizes:

- Human face: `astronaut.png` from `ente/test-fixtures` commit `13c7cf83717140be20b32e6fbb178d5f15ea09ea`. This is the NASA astronaut image used by Ente's indexing fixture set.
- Pet: `images/dog.jpg` from `pytorch/hub` commit `c7895df70c7767403e36f82786d6b611b7984557`, used by its image-classification example.

Image files are fetched from their original repositories and are not redistributed here. The profile pins are independent of Ente's model downloads. Only the installed Ente worker downloads the ML models.

## External runtime contract

The harness loads the installed executable with Playwright, observes the main process's version/architecture/profile path, then connects through the existing preload method `triggerCreateUtilityProcess('ml')`. It receives `utilityProcessPort/ml` and uses Comlink 4.4.2, matching the released dependency.

It calls `analyzeImage` with faces, CLIP and pets enabled, and `computeCLIPTextEmbeddingIfAvailable` until the text model is ready. It checks known-face/known-pet detection, finite nonzero embeddings, expected dimensions, and provider fields. Empty detections on the positive fixtures are failures; empty pet detections on the astronaut image are permitted. CPU fallback is recorded rather than rejected.

Playwright's experimental Electron API needs a usable inspection interface. Launch incompatibility or a missing bridge is `unsupported`; an inference exception, download failure, or a worker that never responds is `failed`. The harness never rewrites Electron fuses or application files to enable instrumentation.

## Adding a release

1. Resolve the exact Ente source commit associated with the release, independently of the release-only repository's `main` commit.
2. Review build configuration, model catalog, binary paths, worker protocol, native result types, and fixture expectations.
3. Add an exact-version profile with verified pins. Do not copy a profile to a new version without reviewing these contracts.
4. If the bridge changed, implement the smallest corresponding adapter in this repository. Unsupported versions/interfaces must not fall through to the old adapter.
5. Run the validator's regression tests and the full native matrix against a known-good candidate. Record any platform limitations.

The profile's version match prevents a newer release from receiving a misleading pass using stale expectations. Future Ente-owned diagnostics could replace the external adapter while preserving the scenario/report contracts.

## Windows ARM64 helper architecture

The 1.7.28 profile expects the separately executed FFmpeg helper to be x64 on Windows ARM64. The shipped file is x64, [ffmpeg-static publishes Windows x86/x64 binaries](https://github.com/eugeneware/ffmpeg-static), and [Windows 11 supports x64 application emulation](https://learn.microsoft.com/en-us/windows/arm/apps-on-arm-x86-emulation). The helper must still execute successfully in `media-tools`; presence alone cannot pass it. The Ente executable, native addon, ONNX Runtime, and VIPS still require native ARM64. Linux ARM64 has no such exception.

## Nightly profile and source reuse

`1.7.29-beta.json` was reviewed against `ente/ente` commit `2ffa837dab0540fd46c8863714ef944498e3b1d5`. The worker/preload interface, packaged native paths, ORT version and all 11 model sizes/hashes match the existing harness. The Rust model download now also checks sizes, and face/pet detection implementation changed; this is a separately reviewed profile, not an automatic copy justified by its version.

The contract hashes Git tree entries under `desktop/`, `web/` and `rust/`, plus the desktop publishing workflow and version/release-note scripts. It includes dependency locks, build scripts, native resources and worker contracts, including additions/removals and file modes. Markdown and desktop changes/docs are excluded. Only the root application version in desktop package.json and package-lock.json (including its root package entry) is normalized. This conservative scope can require review for unrelated web/Rust changes; it cannot silently skip changed dependencies. A truncated tree is blocked.

Nightly preparation resolves the Ente source tag, finds exactly one successful publishing attempt covering every asset's creation/update times, requires all three platform builds and finish-build to succeed, and reads the actual checkout hash in finish-build logs. It does not trust the workflow event head or the release repository's `main`. Any active desktop publishing run causes preparation to block. The search is limited to the latest 100 upstream workflow runs; missing historical evidence is blocked. A future changed upstream workflow requires a review of this evidence contract.

Candidate and baseline assets and source tags are rechecked after execution. Saved plans carry the reviewed profile and its digest, preventing a changed local profile from silently altering a planned run. New report schema v2 includes those identities. Missing credentials or expired upstream logs produce blocked results, never a pass.

A runtime interface mismatch discovered after installation retains installation evidence and marks ML unsupported. A profile unsupported during preparation produces one preparation report and skips native jobs. Failed baseline installation/launch is explicitly attributed to baseline checks; fresh candidate scenarios continue independently.

The upgrade fixture uses `hideDockIcon: false`, a native user preference present in v1.7.27, v1.7.28 and the reviewed nightly, plus an independent profile marker. It reads back the seed and reports expected/actual values after upgrading. The former native `themeMode` fixture was invalid for v1.7.28: that version did not declare it, and the nightly correctly synchronizes the native value from the renderer's theme.

## Default nightly baseline: 2026-09-08

`baselines/nightly.json` pins all 12 installers from source `2ffa837dab0540fd46c8863714ef944498e3b1d5`. They are stored unchanged in the standalone repository’s dated baseline release. Downloads still verify the original Ente SHA-256 and size. Preparation and finalization verify the archive IDs and hashes; moving the original upstream nightly tag is expected and does not invalidate this frozen baseline. A deleted or changed archive blocks the run. Explicit baseline inputs continue to resolve the requested live release.

The identical build can be selected as both candidate and baseline to test reinstallation and profile preservation. A later build under the same rolling tag/version can also be tested against this snapshot; Linux DEB/RPM installations explicitly reinstall same-version candidates. Stable candidates retain their preceding-stable default. Historical validation reports continue to describe the baselines actually used in those runs.

## September 9 nightly review

`profiles/1.7.29-beta-2026-09-09.json` reviews source commit
`af9ac44f3bd6e1e33af385d0347661c648fd6337`, with contract SHA-256
`7c08001aec563066175aad3c00099f9502d838870ceb4e9da89a2df892a78a02`.
The original September 8 profile remains available, and the default archived
baseline still points to that September 8 build.

The [source comparison](https://github.com/ente/ente/compare/2ffa837dab0540fd46c8863714ef944498e3b1d5...af9ac44f3bd6e1e33af385d0347661c648fd6337)
contains 72 commits and 238 changed files. The conservative fingerprint changed
because it covers web and Rust changes as well as desktop contracts. Review found:

- The entire `desktop/` tree is identical (`e72d5cb79242c2ddcd50080a59cca556d1ff0fe5`), including package locks, Electron Builder configuration, resource staging, preload, workers and ORT download configuration. The desktop publishing workflow is also identical (`3269ff8597a2de8a33d8b262fcbc740024ac019a`).
- The renderer ML service tree is identical (`5c2705581f43683429b131100bd291db45047fc5`). The NAPI implementation is identical (`87bdec5d29ecf8b04a1a16ad4785f2ae75968a59`), so the existing Comlink adapter and output contracts remain applicable.
- The model catalog is identical (`faf35f4c7dd1ae1ac75b6e74f0eb53dc3b7c2038`). All 11 model sizes/hashes and fixture expectations remain unchanged. The asset downloader source is unchanged; its Cargo manifest now inherits workspace edition/lint settings.
- Rust ML changes make OCR CPU-only, remove its unused accelerated execution mode, and adjust lint attributes and conditional mutability. The face, pet and CLIP processing contracts and their platform-default provider selection remain unchanged. OCR is outside the current inference coverage.
- Rust workspace/lock changes include new Photos SQLite database modules, rusqlite 0.40.2/libsqlite3-sys 0.38.2, and Locker/workspace refactoring. The Photos NAPI library depends on `ente-ml` and `ente-assets`, not the `ente-photos` database crate; its dependency declarations otherwise remain unchanged. SQLite uses the bundled workspace feature. These changes do not introduce a new required desktop model or resource path.
- Shared HTTP changes require successful responses before reading bodies; other web changes include authentication, gallery/album handling and unrelated app UI. These do not change the external ML bridge. Account migration remains outside this validator's coverage.

This is a separate reviewed contract, not an exception to fingerprint checking.
Unknown future digests still stop preparation. Source review permits testing the
installed binaries; it does not grant a runtime pass. The full matrix must still
check actual installation, resources, inference, model integrity, offline reuse
and upgrade preservation, and report any failures without weakening expectations.


## Release candidate 1.7.29 review

`profiles/1.7.29-rc.json` reviews source commit
`6785c987bd633deb53c1897ec3510c32937ecefd` and contract SHA-256
`73c0d93c02e0b4d05960ede8a33e4819c14fd2021e766f6e3a1617a0c1cf69a3`.
Its application version is `1.7.29`, repository/channel is `ente/nightly`/`nightly`,
and publishing tag is `photos-desktop-v1.7.29-rc`.

The pinned [desktop build workflow](https://github.com/ente/ente/blob/6785c987bd633deb53c1897ec3510c32937ecefd/.github/workflows/photos-desktop-build.yml)
sets `release_tag` to `photos-desktop-v${release_version}-rc` on a release branch,
while package.json/package-lock.json retain `release_version`. The validator
mirrors this naming rule only for `photos-desktop-` tags ending in `-rc`.
For example, a `1.7.30-beta-rc` publishing tag refers to app version `1.7.30-beta`.
Bare stable tags and normal beta app versions retain their original semantics.
The source package version must still match, and all expected package names are
validated against the explicit matrix before installation.

The [source comparison](https://github.com/ente/ente/compare/af9ac44f3bd6e1e33af385d0347661c648fd6337...6785c987bd633deb53c1897ec3510c32937ecefd)
has 18 commits and 21 changed files:

- Desktop package files change only the root app version. Desktop source (`a3625faeecd6c8a39c7c9f6a111a0d8d5054892e`), packaging (`1604d32650f68cdc2cad341f3f4a9372d6d4315e`), resource scripts and publishing workflow match the reviewed September 9 beta.
- The complete NAPI binding tree (`7ddfedf13ad35c931096ef5818c2d044f315f351`), Rust dependency lock (`37fc44209e2d768e861c71d58cbd6ca1fa49e0f4`), model catalog (`faf35f4c7dd1ae1ac75b6e74f0eb53dc3b7c2038`) and renderer ML service tree (`5c2705581f43683429b131100bd291db45047fc5`) are unchanged. The existing adapter, ORT version, all 11 model hashes/sizes, output shapes and packaged-resource expectations remain applicable.
- Rust changes optimize the vector database graph/storage and its development build profile. The NAPI exports exercised by this validator are model loading, image analysis and CLIP text inference; they do not expose vector database search. Search recall and graph persistence are outside this validator's acceptance coverage.
- The web lock updates Next/SWC to 16.3.4, SWC helpers to 0.5.23, Sharp to 0.35.4/libvips 1.3.3, and Vitest to 4.1.11. The desktop lock and separately staged native tools remain unchanged. Renderer launch/bridge checks and actual image inference must still pass against the built output; dependency updates are not normalized out of the fingerprint.
- Other changes update the What's New text/version and web CI checks, without changing the ML bridge contract.

Upstream publishing evidence was captured from successful run
[34319497523](https://github.com/ente/ente/actions/runs/34319497523), including all
three platform build jobs and the finish-build checkout/tag evidence. The RC
contains all 12 expected packages. Its full tag, asset identities and source tag
remain subject to final rechecks. The archived September 8 baseline is unchanged.
Source review authorizes runtime testing; it does not grant a release pass.


## Release candidate 1.7.30 review

`profiles/1.7.30-rc.json` reviews source commit
`e28d06e3ec6a66c35dd01744aa252ed2d65eeb1d` and contract SHA-256
`618d63209d4a6063a80f67688ee4bddf8089cffbcee1561be985639d40c46f24`.
The fingerprint was independently recomputed from the complete source Git tree,
with only the existing documentation/version exclusions. Application version
is `1.7.30`; publishing tag is `photos-desktop-v1.7.30-rc`.

The [source comparison](https://github.com/ente/ente/compare/6785c987bd633deb53c1897ec3510c32937ecefd...e28d06e3ec6a66c35dd01744aa252ed2d65eeb1d)
was reviewed for the installed-resource and external runtime contracts:

- Electron Builder configuration, ORT staging, ML native loader, ML worker,
  FFmpeg worker, desktop IPC types and NAPI dependency declarations are unchanged.
  The utility-process bridge, `analyzeImage` and CLIP text methods, inference
  result fields and dimensions still match `comlink-ml-v1`. All 11 model sizes
  and SHA-256 pins were checked against the candidate model catalog and remain
  unchanged. Model storage keys, download host and fixture expectations remain
  applicable; asset downloader changes are lint annotations.
- Desktop libvips staging advances from 8.16.0 to 8.18.7 at the same packaged
  paths. Image conversion/thumbnail IPC now carries filename extensions; the
  validator's ML fixture calls use the unchanged direct worker interface.
  Desktop dependency changes are the app version and js-yaml 4.3.1 to 4.3.2;
  Electron, Comlink, FFmpeg and ORT expectations are unchanged. The build workflow
  updates action revisions while retaining the publication jobs, checkout/tag
  evidence and 12-package nightly matrix.
- Rust indexing and ONNX session/provider state are refactored without changing
  the external outputs. Added OCR GPU options are opt-in and are not supplied by
  the indexing runtime; its platform-default/CPU policies and fallback remain
  applicable. Face/pet/CLIP changes include lint refactors. Vector storage moves
  to a separate crate; OCR, scanning and vector-search behavior are outside this
  validator's inference coverage.
- Rust image processing adds bounded PNG decoding and refactors ICC conversion.
  The existing image-analysis entry point and decoded RGB/dimension contract
  remain available. Actual fixture detection and finite embeddings must still
  pass; source review cannot establish equivalent pixels or runtime correctness.
- Renderer changes include authentication/session refactoring, ML database and
  people UI behavior, image conversion and shared dependencies. The login view
  retains the existing LoginForm and utility-process bridge. The harness still
  checks the actual installed renderer and preload; account migrations and
  application-level indexing persistence remain outside its coverage.

This profile authorizes the existing 28 native scenarios, with unchanged model,
architecture, signature, runtime, offline and upgrade checks. It does not weaken
fingerprint matching or accept unknown future source contracts. The archived
September 8 baseline is unchanged. A source review permits testing and does not
assert that any installed candidate or baseline passes.

## Release candidate 2.0.0 review

`profiles/2.0.0-rc.json` reviews source commit
`e925c1c9e8ed4a42ba43abb24538be4091def6bb` and contract SHA-256
`420668600b63085a62244ee5f4532c7620d0d4bde1f9c1c65280f1bb2ae0912c`.
Application version is `2.0.0`; publishing tag is `photos-desktop-v2.0.0-rc`.

The [source comparison](https://github.com/ente/ente/compare/e28d06e3ec6a66c35dd01744aa252ed2d65eeb1d...e925c1c9e8ed4a42ba43abb24538be4091def6bb)
(3,287 commits) was reviewed for the installed-resource and external runtime
contracts:

- **FFmpeg moved.** `ffmpeg-static` is removed. `scripts/ffmpeg.js` stages
  pinned `ente/ffmpeg-packaging` 9.0.2 builds into `build/ffmpeg`, which
  Electron Builder copies to `resources/ffmpeg/ffmpeg[.exe]` (ffprobe is
  filtered out). The main process passes that path to the FFmpeg worker. The
  profile records this as `ffmpegDirectory: "ffmpeg"`; profiles without the
  field keep the previous `app.asar.unpacked/node_modules/ffmpeg-static` path.
  Windows ARM64 now has its own `windows-arm64` archive, so the x64 helper
  exception is removed and native ARM64 is required. If the shipped binary is
  still x64, the Windows ARM64 installed-files check fails and the exception must
  be re-reviewed rather than restored by assumption. macOS uses a universal
  archive and still requires both architectures. On macOS, `extraFiles` lands in
  `Contents/resources`, which matches `process.resourcesPath` on the
  case-insensitive hosted APFS volumes.
- **ONNX Runtime 1.28.1 → 1.31.0.** `ort.js` and `ml-native.ts` move to the new
  library names at the same `resources/onnxruntime/<arch>/` paths.
- **Renderer serving.** `next-electron-server` is replaced by an in-app `ente://app`
  protocol handler serving the same ASAR `out/` export. The renderer URL,
  `#__next` root and preload `triggerCreateUtilityProcess` bridge are unchanged.
  Preload adds `fs.statBirthtime` only.
- **ML contracts unchanged.** `ml-worker.ts` is identical. NAPI changes only
  `init_ort`'s result handling and makes `AssetStore` construction fail on a
  model-migration error instead of logging it. The external outputs still match
  `comlink-ml-v1`. All 11 model sizes and SHA-256 pins match the candidate
  catalog; the only new hashes in `assets.rs` belong to unit-test fixtures. The
  download host is still `models.ente.com`, and the asset store layout
  (`<userData>/assets/models/<key>/<file>`) is unchanged. New staged-import and
  verification-receipt logic is internal.
- **Build and dependencies.** Electron 42.5.0 → 42.11.18, electron-builder
  26.15.3 → 26.18.0, zod 4.6.6. libvips stays 8.18.7 (now `-1`, pinned by size and
  hash) at the same paths. Pacman packages declare an explicit dependency list.
  The build workflow updates action revisions and removes the macOS ffmpeg-static
  lipo step, while keeping the publication jobs, checkout/tag evidence and the
  12-package nightly matrix.

The validator change is limited to resolving the FFmpeg executable from the
profile in `installed-files` and `media-tools`. This profile authorizes the
existing 28 native scenarios with unchanged model, signature, runtime, offline
and upgrade checks. The default archived September 8 baseline (1.7.29-beta)
exercises the 1.7 → 2.0 installer upgrade. A source review permits testing and
does not assert that any installed candidate passes.

## Archived baseline: stale Pacman dependency

The archived 1.7.29-beta Pacman packages declare `http-parser`, part of
electron-builder's default Pacman dependency list at the time. Current Arch and
Arch Linux ARM repositories no longer provide it, so every Pacman upgrade
scenario failed while fetching dependencies, before either build was installed.
Fresh Pacman scenarios for 1.7.31-beta and 2.0.0-rc pass because those builds
declare an explicit dependency list without it.

`baselines/nightly.json` therefore lists `pacmanAssumeInstalled: ["http-parser"]`
with its reason. Only the baseline's dependency fetch and `pacman -U` receive
`--assume-installed http-parser`. The candidate is always fetched and installed
with its full declared dependency set. Electron bundles its own HTTP parser; the
baseline must still pass `baseline-launch`, so a dependency it actually needed
would still fail the scenario. The archived installers, IDs and hashes are
unchanged. Explicit live baselines carry no such field and stay strict.
