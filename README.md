# Giga Pisar for Windows — fork by kolomyts192

Push-to-talk Russian dictation for Windows 10/11, powered by Sber's open
[GigaAM](https://github.com/salute-developers/GigaAM) model. Everything runs
on the CPU, offline; no audio ever leaves the machine.

This is a fork of [`moznoazachem/giga-pisar-win`](https://github.com/moznoazachem/giga-pisar-win)
based on `c105074` (v1.0.24) with computer-audio capture and fixes for several
open upstream issues. Recognition models, the Brain, text insertion, hotkeys,
overlay, installer and update mechanism come from upstream.

## Ready builds (this fork)

Prebuilt archives live in this fork's releases — nothing depends on an upstream
merge:

**https://github.com/kolomyts192/giga-pisar-win/releases/tag/v1.0.24-fixes.1**

- `GigaPisar-Portable-win-x64.zip` — portable build, no installation, the v4
  speech model is already inside. Extract it to a writable folder or a USB
  stick and run `GigaPisar.exe`.
- `GigaPisar-Setup.exe` — regular per-user installer (no admin rights); the
  model is downloaded on first run.

The archives are not code-signed, so SmartScreen may warn: choose
"More info → Run anyway".

## What this fork adds

- **Computer audio (WASAPI loopback).** Settings → Dictation → **Audio source**
  or tray menu → **Audio source**: `Microphone` (default) or `Computer audio` —
  what the default playback device is playing: meetings, lectures, video. No
  virtual audio cable is needed; only the selected source is opened and only
  while recording. Backend in the log: `wasapi-loopback/...`.
- **Replacement dictionary** (#18, #24). Settings → **Dictionary**: left column —
  what Pisar hears (variants separated by commas), right column — how to write
  it. Whole-word, case-insensitive, NFC, a space/hyphen inside a variant
  matches a space, hyphen or nothing; the longest match wins, replacements are
  literal and never rescanned; the word «Писарь» is never changed. The
  dictionary is applied to the raw transcript before the Brain.
- **Portable mode** (#27). An empty `portable.flag` next to `GigaPisar.exe`
  keeps `settings.json`, `model\`, `brain\`, `pisar.log` and `last.wav` in the
  app folder instead of `%APPDATA%` / `%LOCALAPPDATA%`. Self-update and "Start
  when I sign in" are disabled in portable mode. `portable.ps1` builds the ZIP
  (with `-IncludeModel` the v4 model is bundled).
- **Models folder** (#14). Settings → Dictation → **Models folder**: pick
  another disk or folder for the speech model and the local Brain; already
  downloaded `model\` and `brain\` are moved there (copied and removed across
  volumes), existing folders in the destination are kept, and the app restarts.
  Free space is checked on the chosen volume.
- **Console clipboard fix** (#21). With "Keep dictation on the clipboard" off,
  Windows Terminal, conhost (cmd, PowerShell, WSL), mintty and PuTTY receive the
  text typed directly via `SendInput`; the clipboard is not touched and no
  longer "blinks" between the dictation and the previous contents.
- **Gemini defaults** (#9). Retired `gemini-2.5*` / `gemini-2.0*` models are
  hidden, a saved stale model is replaced by a currently offered one, and the
  default preferred model is `gemini-3.8-flash`. `AQ.` keys and skipping
  `reasoning_effort` for Gemini (already in 1.0.24) are covered by tests.

Not in this fork yet: custom user hotkeys (#10), local Brain on Qwen 3.5 (#25),
Windows 7 (#22 — .NET 10 and ONNX Runtime require Windows 10 or later).
Limitations: loopback records the whole default playback device (notifications
included) and only the default output; a take is recognized after the key is
released (5-minute limit, not streamed word by word).

## Changes from upstream (this fork)

| File | Change |
|---|---|
| `src/App/Recorder.cs` | `CaptureSource { Microphone, SystemAudio }`; loopback capture of the default render endpoint via `WasapiRecorderBuilder.WithLoopbackCapture()`; source-aware device helpers and backend label; loopback does not trigger the microphone-only "digital silence → device format" fallback. |
| `src/App/AppPaths.cs`, `ModelStorage.cs` | portable storage resolution (`portable.flag`), moving `model\` / `brain\` to another folder, free-space helper for UNC paths. |
| `src/App/WordDictionary.cs` | replacement dictionary engine (matching, validation, compiled snapshot) and the editable table row. |
| `src/App/Settings.cs` | new settings: `AudioSource`, `ModelsDir`, `DictionaryRules`; configurable models root; paths delegate to `AppPaths`. |
| `src/App/SettingsWindow.xaml`, `.xaml.cs` | Audio source picker; models folder row; new **Dictionary** tab; portable hides autostart/updates; About shows the active source and portable note. |
| `src/App.xaml.cs` | separate microphone and computer-audio recorders, fixed per take; tray "Audio source" switch; dictionary applied before the Brain; models folder change and restart; portable mode disables update checks and shows storage diagnostics (`--storage-info`); `--mic-test out.txt [system]`. |
| `src/App/TextInserter.cs` | consoles get typed text directly when keeping on the clipboard is off. |
| `src/App/BrainProviders.cs`, `BrainServerPanel.xaml.cs` | retired Gemini models filtered, stale saved model replaced, current default picked. |
| `src/App/Autostart.cs`, `LocalBrain.cs`, `ModelDownloader.cs` | autostart no-op in portable mode; Brain and model downloads use the chosen models root; free space and temp archive stay on the target volume. |
| `tests/GigaPisar.Tests/*` | +18 test cases: loopback capture, dictionary matching/validation, portable/model-folder paths, moving models, Gemini selection/filtering (101 total: 100 passed, 1 skipped). |
| `portable.ps1`, `README.md` | portable ZIP builder; this documentation. |

## What the app does on your machine

- Installs a global low-level keyboard hook to see the dictation key before
  other apps do. It compares every key event with the configured key and
  swallows only that key; nothing is stored or logged.
- Captures the selected audio source only while recording: the default
  microphone, or with Computer audio selected, what the default playback device
  is playing (WASAPI loopback). The other source is not opened.
- Optional **Brain**, off by default: an AI model edits the dictated text on
  command, as in the macOS app. End a phrase with "Писарь, исправь" (fix it),
  "Писарь, сократи" (shorten), "Писарь, переведи на английский" (translate)
  and so on; without the address the text is inserted at once and no model
  sees it. With text selected when you press the key, what you say becomes a
  command on that selection and the answer replaces it (Ctrl+Z brings the
  original back); "Commands on selected text" turns this off. "Edit on the fly"
  sends every dictation through the Brain.
  - **In the cloud or on your own server**: pick the service (DeepSeek,
    OpenRouter, OpenAI, Groq, Gemini, Anthropic, Z.ai) and paste the key in
    Settings → Brain; the service is recognized from the key, the model list
    loads and a model is chosen. Own servers (LM Studio, Ollama, llama.cpp)
    take an address instead. Only text is sent, never audio: the dictation,
    or the selected text for a command on a selection. The key is stored
    encrypted with Windows DPAPI.
  - **On this computer** (llama.cpp + Qwen3-4B, about 2 GB, fully offline) is
    built in but not offered yet; it comes with a later release.

  While the Brain and selection commands are on, each press of the key asks Windows (UI Automation)
  for the selected text of the focused control; nothing is read otherwise,
  terminals are skipped, and nothing is stored. If the Brain fails, the text
  is inserted as recognized and a selection is left untouched. The tray menu
  always shows where the Brain runs.
- Downloads the model once (about 200 MB) from the
  [giga-pisar-cli](https://github.com/moznoazachem/giga-pisar-cli) releases
  and verifies each file's SHA-256. In portable mode or with a custom models
  folder it lives next to the exe / in the chosen folder instead of
  `%LOCALAPPDATA%\GigaPisar\model`.
- Keeps settings in `%APPDATA%\GigaPisar\settings.json` and a small log
  (take lengths, levels, errors; never text or audio) in
  `%LOCALAPPDATA%\GigaPisar\pisar.log`.
  A Brain API key is stored there encrypted with Windows DPAPI for the current user.
  In portable mode settings and log live in the app folder; a custom models
  folder on another disk stays on uninstall.
- Optionally keeps the last take as `last.wav` in the same folder for
  troubleshooting (off by default; deleted when the option is turned off).
- Starts with Windows if you left that box checked in the installer; the
  tray menu and Settings can change it (not in portable mode). Uninstalling
  removes the model, settings and log.

## Portable build (ZIP, no installation)

A portable copy keeps everything next to `GigaPisar.exe` and needs no installer
or admin rights: put an empty file `portable.flag` into the app folder. Then
`settings.json`, `model\`, `brain\`, `pisar.log` and `last.wav` live in that
folder instead of `%APPDATA%` / `%LOCALAPPDATA%`. Extract it to a writable
folder or a USB stick (not `Program Files`); self-update and "Start when I sign
in" are disabled in portable mode. Update by replacing the program files while
keeping `settings.json` and `model\`. Brain API keys stay encrypted with Windows
DPAPI for the current Windows user, so on another account they are asked for
again.

Build the archive with `.\portable.ps1` (small; downloads the model on first
run) or `.\portable.ps1 -IncludeModel` (about 250 MB, the v4 speech model is
already inside `model\`). The archive is `dist\GigaPisar-Portable-win-x64.zip`.

## Layout

- `src/Core`: recognition engine: log-mel features, ONNX Runtime sessions,
  greedy RNN-T decoding, SentencePiece decoding. A port of `giga_core.py`
  from giga-pisar-cli.
- `src/App`: tray application (WPF + WinForms tray icon): microphone and
  computer-audio (WASAPI loopback) capture, keyboard hook on its own
  message-loop thread, text insertion, overlay, settings, model download.
  `WordDictionary.cs` — replacement dictionary; `AppPaths.cs` /
  `ModelStorage.cs` — portable storage and models folder.
- `portable.ps1`: builds the portable ZIP (with or without the model).
- `installer/setup.iss`: Inno Setup script (Russian and English wizard).
- `tools/make_icon.py`: builds `app.ico` from the macOS iconset.
- `build.sh`: cross-build from macOS over SSH to a Windows machine
  (settings in an untracked `build.local`, see the script header).

## Build

Release installers of the upstream project are built by GitHub Actions on
GitHub's Windows runners, from the upstream repository. In this fork the
installer and portable ZIP are built locally:

```
dotnet publish src/GigaPisar.csproj -c Release -r win-x64 --self-contained true -o dist\app
ISCC.exe installer\setup.iss          # dist\GigaPisar-Setup.exe
.\portable.ps1 -IncludeModel          # dist\GigaPisar-Portable-win-x64.zip
```

To build locally you need the .NET 10 SDK and Inno Setup 6 on Windows.

Headless check of the engine against a 16 kHz mono WAV file:

```
set PISAR_MODEL_DIR=C:\path\to\model
GigaPisar.exe --transcribe input.wav result.txt
```

`PISAR_MODEL_DIR` is honoured by this headless mode only; the tray app uses
`%LOCALAPPDATA%\GigaPisar\model`, the portable folder, or the models folder
chosen in Settings.

Check a capture source without the tray app (the second form records the default
playback device in loopback mode; play something to hear it):

```
GigaPisar.exe --mic-test out.txt           # 2 s from the default microphone
GigaPisar.exe --mic-test out.txt system    # 2 s from the default playback device
```

Show where this copy keeps its data (portable or installed):

```
GigaPisar.exe --storage-info out.txt
```

Unit tests of capture, dictionary, storage and provider selection need no
microphone and run on Windows, Linux or macOS:

```
dotnet test tests/GigaPisar.Tests
```

## Code signing

The installers are not code-signed yet, so Windows shows "Windows protected your
PC" on the first run: choose "More info", then "Run anyway".

## Privacy

Giga Pisar collects no telemetry and sends nothing about you or your speech
anywhere on its own. Speech is recognized on your computer; audio never
leaves it. The only network traffic:

- the one-time download of the speech model from this project's GitHub
  releases;
- an update check against `update.json` in the upstream repository every few
  hours (disabled in portable mode and can be turned off in Settings);
- only if you turn on the Brain in the cloud: the recognized text (or the
  selected text, for a command on a selection) goes to the service you chose,
  under that service's own privacy policy (for example
  [DeepSeek](https://platform.deepseek.com/downloads/DeepSeek%20Open%20Platform%20Privacy%20Policy.html),
  [OpenAI](https://openai.com/policies/privacy-policy/),
  [OpenRouter](https://openrouter.ai/privacy)). The Brain is off by default.

Settings, models and the log stay in your user profile and are removed by the
uninstaller. A portable copy keeps them in its own folder; a models folder on
another disk is left in place on uninstall.

## License

MIT.
