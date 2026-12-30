# AGENTS.md

Engine plugins and shared manifests for Perelisto (`qbitoks/perelisto`). Product overview: `README.md`.

## Layout
- `tts-common/` — `PerelistoTtsService` (Android `TextToSpeechService` over a `Synthesizer`), `VoiceStore`
  (pack downloads in `files/voices/<id>/`, HTTPS only, optional SHA-256), `VoicesActivity` (the app's one screen).
- `tts-piper/` — sherpa-onnx Piper voices; `tts-silero/` — Silero via onnxruntime-android (Russian only).
- `documents/` — Perelisto Документы (AGPL-3.0): `pdfium/` + `viewer/` are MJ PDF's engine (Mudlej), `reflow/` is k2pdfopt
  (prebuilt `.so`, `reflow/native/build.sh`), `djvu/` is DjVuLibre + JNI (`djvu/native/build.sh`), `app/` is the Perelisto-style UI;
  protocol with Perelisto in `app/.../PerelistoLink.kt` (Perelisto side: `core/data/.../modules/PdfModule.kt`). Details: `documents/README.md`.
- `modules.json` — read by Perelisto (`core/data/.../modules/ModuleIndex.kt`); CI rewrites an entry on release.
- `catalogs.json` — Perelisto's preset catalogs (`CatalogPresets`); Perelisto keeps a bundled copy as fallback.

## Rules
- Engines must be signed with Perelisto's certificate (SHA-256 `4331fb97926d57ba1894e3e310d923e1f6092c8602398429b0c292f9251fe854`); Perelisto refuses other APKs.
- Keep `modules.json` and `catalogs.json` backward compatible: add fields, never rename; bump `version` on a breaking change.
- Voice names are stable API (`piper-<id>`, `silero-ru_<name>`): Perelisto saves them in its prefs.
- sherpa-onnx `OfflineTts` and ORT sessions are used only from the service's synthesis thread.
- Release: bump version, tag `<engine>-v<versionName>`; see `README.md`.

## Check
`./gradlew :tts-common:testDebugUnitTest :tts-silero:testDebugUnitTest :tts-piper:assembleRelease :tts-silero:assembleRelease :documents:app:assembleRelease`
