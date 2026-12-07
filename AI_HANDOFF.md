# Aether — AI handoff

This file is the whole brief. It is self-contained: you do not need any other document, and you
should not ask the owner for one.

You are changing **Aether**, an Android app owned by Ahmed Khereba (GitHub `Khereba1`). He works only
from an Android phone in Termux: no computer, no Android Studio, no coding background. He cannot
compile, run or debug anything locally. He pushes to GitHub and GitHub Actions builds the APK. Every
change you send ships blind, so be careful and conservative, and say honestly what you did not verify.

## 1. The app

- **Name:** Aether · **version 1.2.2** (`versionCode 7`)
- **applicationId:** `com.khereba1.aether` · **source namespace:** `com.khereba1.app`
- **SDK:** minSdk 29, targetSdk 34, compileSdk 35
- **Languages:** Arabic + English (the app's chrome is English LTR; chat text is bidi-aware)
- **Permissions:** INTERNET and `com.termux.permission.RUN_COMMAND`. Nothing else.
- **allowBackup:** true

A chat client for a coding agent that runs **on the phone**, not in the cloud. The AI CLI (the `agy`
CLI, plus `gemini` and `claude` if they are installed) runs inside an Ubuntu environment under Termux
`proot-distro`. Aether's job is to be a good front end for it:

- A small Python bridge server that Aether installs into Ubuntu and starts on `127.0.0.1:8765`.
- Streaming chat over NDJSON, with a persistent conversation id so context survives between messages.
- Per-project workspaces (`~/aether_workspaces/<slug>`), each with its own `GEMINI.md` rules file,
  file browser, single-file download, zip export and upload.
- A model and effort picker that asks the CLI what models the signed-in account actually has.
- Markdown rendering in the chat (code blocks with a copy button, headings, lists, quotes, links).
- Smart file cards: one changed file gives Open + Share, several give a ZIP.
- A Stop button that cancels the running generation.
- A setup screen that walks through Termux, `proot-distro`, Ubuntu and the CLI, with copyable commands.

## 2. Stack and versions

Kotlin + **Jetpack Compose Material 3**, single module `app`. No networking library: the bridge client
is plain `HttpURLConnection` against localhost.

| Piece | Version |
| --- | --- |
| Gradle | 8.10.2 (installed by the workflow, there is no wrapper in the repo) |
| AGP | 8.7.3 |
| Kotlin | 2.0.21 |
| JDK | 17 |
| Compose BOM | 2024.10.01 |
| core-ktx | 1.13.1 |
| activity-compose | 1.9.3 |
| lifecycle-runtime-ktx / viewmodel-compose | 2.8.7 |
| kotlinx-coroutines-android | 1.9.0 |

Fonts are embedded in the repo (`res/font`: Noto Sans Arabic regular/bold and Noto Naskh
regular/bold) — do not download fonts in the workflow, and do not remove these files while any
typography still references them.

**You may change the stack, the libraries, the minSdk and the targetSdk** when the app needs it — a
smaller or faster APK, a better library, a newer API level. The table above is a starting point, not
a requirement. Two rules:

1. Every version you pick must actually exist in the repository it comes from. Check it; never guess
   a version number. A wrong version is a failed build the owner cannot debug.
2. If you change a version or a library, say so in your answer, with the reason.

What "professional" means to this owner: a real designed interface, a small APK, fast start, Arabic
and English done properly, and no permission the app does not need.

## 3. Files (`app/src/main/java/com/khereba1/app`)

- `App.kt` — Application, prefs, logging.
- `MainActivity.kt` — the single activity and navigation between Setup and Chat.
- `AetherViewModel.kt` — the state holder: projects, current chat, streaming state, model list, errors.
- `data/BridgeScripts.kt` — **the Python bridge as an embedded string** (`bridge_version` 1.2.0). This
  is the most delicate file in the app: it is a shell/Python script inside a Kotlin string, and the
  app writes it into Ubuntu and restarts it when the version changes.
- `data/TermuxBridge.kt` — launching things through Termux `RUN_COMMAND` (the bootstrap that starts
  `proot-distro` Ubuntu and the bridge daemon), plus the `termuxFastWakeCommand` used on app launch.
- `data/BridgeClient.kt` — HTTP to `127.0.0.1:8765`: `/health`, `/models`, `/projects`, `/rules`,
  `/files`, `/file`, `/zip`, `/upload`, `/chat` (NDJSON stream), `/chat/cancel`.
- `data/LocalStore.kt` — what the app keeps on its own side: selected project, conversation ids, last
  model/effort.
- `data/Models.kt` — the data classes for the bridge's JSON.
- `ui/ChatScreen.kt` — the chat: message list, composer, Stop, the Model & Effort pill in the top bar,
  file cards.
- `ui/MarkdownText.kt` — the Markdown renderer.
- `ui/SettingsScreen.kt`, `ui/SetupScreen.kt`, `ui/Theme.kt` — settings, the setup walkthrough, and the
  theme/typography (all 15 Material 3 text slots use the Noto Arabic family).
- `res/xml/network_security_config.xml` — cleartext allowed **only** for `127.0.0.1` and `localhost`.
- `res/xml/file_paths.xml` — the FileProvider paths used for sharing generated files.

## 4. Invariants — do not break these

1. **The bridge listens on `127.0.0.1` only.** Never bind `0.0.0.0`, never expose the port to the
   network, never add a LAN mode. The bridge has no authentication and it runs shell commands.
2. **Cleartext stays limited to localhost.** Do not widen `network_security_config.xml`.
3. **No permission beyond INTERNET and `RUN_COMMAND`.** No storage permission, no notification
   listener, no accessibility service.
4. **Never log or display the user's CLI tokens or API keys.** The bridge reads whatever the CLI
   already has; Aether must never print it into a chat, a file or a log line.
5. **The bridge script must be written with correct escaping.** It is a Python file inside a shell
   launch inside a Kotlin string; `$(...)`, `$VAR`, quotes and backslashes have caused real bugs here
   (1.0.2, 1.2.1, 1.2.2 were all escaping or process-management fixes). When you change it, use a raw
   Kotlin string with an explicit delimiter, escape every `$` that must reach the shell literally,
   and say in your answer that you could not test the script.
6. **Never kill processes by a broad pattern.** `pkill -f aether_bridge.py` once killed its own
   bootstrap script. Use the PID file (`~/aether/bridge.pid`) and, if a pattern is unavoidable, a
   bracketed regex (`[a]ether_bridge.py`).
7. **A failed bridge must degrade, not crash.** Every HTTP call has a timeout, and every failure shows
   a readable state in the UI with a way to retry or re-run setup.
8. **Do not change the bridge's URL shape or the app's request/response contract in one side only.**
   The bridge version string exists so the app can upgrade an old installed script; bump it when the
   script changes, or the phone keeps running the old one.
9. **Signing key only from GitHub Secrets.** Never the public AOSP test key, never a committed
   keystore, and never ask the owner for the keystore or its password.
10. Never name a function `setX`/`getX` when a property `X` exists — the JVM signature clash fails the
    build.
11. Every new string goes into `values/strings.xml` **and** `values-ar/strings.xml`; a missing
    translation fails the release build.
12. Bump `versionCode` (+1) and `versionName` in `app/build.gradle.kts` with every functional change.
13. `Icons.AutoMirrored.Rounded.*` — the `AutoMirrored` casing is required with the Compose version in
    use (1.0.1 was a build failure over exactly this).

## 5. How it works (read before touching `BridgeScripts.kt` or `TermuxBridge.kt`)

- On launch the app checks `/health`. If the bridge answers with the expected `bridge_version`, it goes
  straight to chat; otherwise it offers setup, or rewrites and restarts the bridge when the version is
  old.
- Termux cannot be started in the background by another app on modern Android. The app therefore runs
  the Termux command through `RUN_COMMAND` with `com.termux.permission.RUN_COMMAND`; if that is not
  granted, the setup screen gives the owner the exact command to paste into Termux. Both paths must
  keep working.
- The launch wake command (`termuxFastWakeCommand`) is a ~180-byte `setsid` one-liner on purpose: a
  longer or differently quoted command failed on the device. Do not "improve" it without a reason.
- Chat streaming: the app POSTs `/chat` and reads NDJSON line by line, appending to the last message.
  The conversation id comes back and is stored per project; "New Session" clears it.
- Stale sessions: when the CLI reports an unknown conversation, the bridge retries once without the
  conversation id instead of failing the message.
- Projects are directories under `~/aether_workspaces/<slug>`; the slug is derived from the name and
  must stay filesystem-safe. Rules are the project's `GEMINI.md`.
- Files the AI creates are surfaced as cards. Sharing uses the FileProvider in `file_paths.xml`.

## 6. Build and release (how the APK is made)

- Workflow: `.github/workflows/build.yml`, runs on every push to `main` and on manual dispatch.
- Steps: JDK 17, Android SDK 35 + build-tools 35.0.0, Gradle 8.10.2 (installed by the workflow —
  there is **no** `gradlew` in this repo, do not add one), then the build.
- Signing: keystore and passwords come from GitHub Actions secrets (`KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`), set up by `setup_signing.sh`. When the secrets are
  missing the build falls back to the debug key so it never fails — do not remove that fallback.
- Output: artifact `app-release`, and the **`latest`** release:
  `github.com/Khereba1/Aether/releases/tag/latest` (file `Aether.apk`), replaced on every successful
  build.
- `bash share_zip.sh` builds a clean `<folder>-for-AI.zip` without keys, env files, build output or
  APKs, for sending the project to an AI.

## 7. What to send back (exact format)

1. A short answer in plain language: what you changed and why. The owner writes Egyptian Arabic mixed
   with English technical terms; reply the same way.
2. **One zip named `aether-fix1.zip`, `aether-fix2.zip`, …** (app name + `fix` + number, never a bare
   `fix1.zip`). It contains **only the changed and new files, complete** — never snippets, never
   diffs — with paths relative to the project root, e.g.
   `app/src/main/java/com/khereba1/app/data/BridgeScripts.kt`. If you cannot produce a zip, give each
   file in full in its own code block with its path and say so.
3. `app/build.gradle.kts` included, with `versionCode` +1 and `versionName` raised.
4. The install command, ready to copy:
   `cd ~/aether && unzip -o "$(ls -t ~/storage/downloads/aether-fix*.zip | head -1)" -d . && git add . && git commit -m "short message" && git push`
5. One honest line that nothing was compiled or tested, and what to check first on the phone.
6. If the build fails, the owner sends the lines containing `e: ` from the Actions log. Fix only
   those lines.

## 8. How to test it (the owner has no computer)

After the push, wait for the Actions run, install `Aether.apk` from the `latest` release over the old
one. Then on the phone: open the app and confirm the health check passes (if the bridge version
changed, the first launch should upgrade and restart it); create or open a project; send one short
message and watch it stream; press Stop mid-answer and confirm it stops; open the model picker and
check the list matches the account; ask for a file and check the card opens or shares it. If the app
says the bridge is not reachable, the setup screen's command run in Termux is the first thing to try,
and the bridge's own output in Termux is the log to read.

## 9. Current state

- Version 1.2.2 is the newest work: the fast wake command, the Ubuntu existence check and a shell
  escaping fix. The bridge script has been the source of every serious bug so far (process killing,
  escaping, wake-up) — treat changes there as the riskiest kind.
- The setup path assumes `proot-distro` with an Ubuntu install and a CLI called `agy` on `PATH` inside
  it. If the owner installs a different CLI, the bridge's `/health` and `/models` are where to add it.
- Nothing is unit-tested; the app has no test directory. The owner's reports from the phone are the
  only test evidence.
