# Tegimen

**Version:** `1.0.1` · **Documentation Revision:** `14/12/2026` · **License:** [GNU AGPL-3.0](LICENSE)

**Tegimen** is a strictly offline, local-first personal vault for Windows built on Neutralinojs (`v6.11.0`) and Microsoft Edge WebView2. It encrypts your watchlists, checklists, notes, and letters locally with Web Crypto **AES-256-GCM**—with zero accounts, zero cloud sync, zero telemetry, zero external network dependencies, and **0 MB idle RAM** when closed.

## Features

- **Blank Initial State**: Starts completely empty with zero preloaded entries or sample data.
- **Four Native Entry Types**:
  - **Watchlist**: Structured table with **All / Pending / Watched** filters, clickable status toggles with strikethrough styling, `tabular-nums` release years, live item counters, and **Bulk Paste Import** (`Title (Year)`, `Title - Year`, or bare `Title`, one per line).
  - **Checklist**: Quick item entry, check-off toggles, remaining/completed counts, and one-click **Clear Done**.
  - **Note**: Distraction-free prose editor with live word and character counts.
  - **Letter**: Structured correspondence view with Date, Recipient, Subject, Body, and Sign-off fields formatted for clean printing.
- **Organization & Search**: Instant local search across titles and entry contents, entry-type filtering, and entry pinning (pinned items stay at the top, sorted by most recently updated).
- **Formatting & Accessibility**:
  - Three built-in themes: **Pitch Black** (`#000000` / `#FFFFFF`, default), **High Contrast Light** (`#FFFFFF` / `#000000`), and **Soft Dark** (`#111317` / `#ECEFF4`).
  - Live **Formatting** controls for font family (System Sans, Classic Serif, Monospace), font size (`14px`–`20px`), line height (`1.4` / `1.65` / `1.9`), content width (`640px` / `820px` / `1060px` / Full), and text alignment (`Left` / `Justify`).
  - Persistent **Show / Hide** visibility toggles on all passphrase inputs (replacing WebView2's vanishing `::-ms-reveal` control) that stay usable after blur and automatically re-mask on submit, modal close, lock, or Clear Data.
  - Built to WCAG 2.2 accessibility practices using native `<dialog>` modals, explicit `aria-pressed` filter groups, and top-layer popover notifications.
- **Permanent Vault Reset (Clear Data)**: Reachable anytime from **Passphrase & Session** when unlocked and from the locked **Gate** screen whenever local vault files exist (hidden on a clean first-time Create Vault gate). Confirms destructively, deletes `tegimen.enc`, `tegimen.enc.bak`, and `tegimen.enc.tmp`, actively verifies disk deletion, scrubs memory and DOM fields, resets formatting to Pitch Black defaults on the fresh Create Vault gate, and clears the Windows session credential.
- **Zero Idle Footprint**: Closing the window runs a bounded save flush (up to `2500 ms`) and exits the process completely via `Neutralino.app.exit()`, leaving no background service or system tray icon running.

## Security & Architecture

| Layer | Implementation |
| --- | --- |
| **Cipher** | Web Crypto API `AES-256-GCM` with a fresh random 96-bit (12-byte) IV on every write |
| **Key Derivation** | `PBKDF2-HMAC-SHA256` (`600,000` iterations) with a 16-byte random salt (minimum 8-character master passphrase) |
| **Passphrase Rotation** | Verifies current passphrase via constant-time SHA-256 key verifier, derives a fresh 16-byte salt, and commits re-encrypted disk state before updating memory |
| **Atomic Persistence** | Serialized write queue: snapshots healthy `tegimen.enc` to `tegimen.enc.bak`, writes full ciphertext to `tegimen.enc.tmp`, then swaps into `tegimen.enc` (with overwrite-copy fallback on Windows and best-effort non-fatal `tegimen.enc.tmp` cleanup) |
| **Crash Recovery** | Startup detects missing or unreadable `tegimen.enc` and offers built-in `tegimen.enc.bak` snapshot recovery without overwriting the healthy backup |
| **Permanent Reset (Clear Data)** | Re-entrancy-locked reset reachable from **Passphrase & Session** (unlocked) and the locked **Gate** screen (when local vault files exist): cancels pending saves, removes `tegimen.enc`, `tegimen.enc.bak`, and `tegimen.enc.tmp` through the persistence queue, actively verifies absence on disk, scrubs memory/DOM, resets to Create Vault, and clears the Windows session credential |
| **Session Unlock (Optional)** | Stores derived session key in Windows Credential Manager (`CRED_PERSIST_SESSION`) via `powershell.exe` + Win32 `advapi32.dll` (`CredWriteW` / `CredReadW` / `CredDeleteW` / `CredFree`) using redirected `stdIn` JSON transport |
| **Sandbox Policy** | `tokenSecurity: "one-time"`, inspector and file logging disabled, `filesystemScopes` locked to `${NL_PATH}` and `${NL_OSHOMEPATH}`, `commandAllowList` restricted to `powershell.exe`, minimal 11-method `nativeAllowList` |

- **No Backdoors or Recovery Service**: Forgotten master passphrases cannot be recovered.
- **Windows Logon-Session Key Hygiene**: When **Stay unlocked for this Windows logon session** is enabled, secret material is passed exclusively via redirected child-process standard input (`stdIn` JSON)—never via command-line arguments or disk—and zeroized in both managed and unmanaged memory buffers. Session credentials expire automatically on Windows sign-out or reboot, and can be wiped immediately via **Lock**, **Clear Windows Session Credential**, or **Clear Data**.
- **PowerShell `commandAllowList` Scope**: `neutralino.config.json` restricts `commandAllowList` strictly to `powershell.exe`, paired with bare `powershell.exe` invocation in `vault-core.js` so Neutralinojs v6.11.0's shell-quote tokenizer matches `argv[0]` literally without Windows path-separator rejections (`NE_OS_CMDNALW`). The compact script keeps the UTF-16LE Base64 `-EncodedCommand` payload well below `cmd.exe`'s 8,191-character command-line ceiling, reads redirected `stdIn` JSON via PowerShell's `$input` stream (with `[Console]::In.ReadToEnd()` fallback), binds `CredFree` with an explicit `EntryPoint="CredFree"` P/Invoke attribute, exits non-zero on empty `stdIn` (`exit 3`) or unrecognized actions (`exit 4`), and enforces strict `OK` response verification in `writeSessionCredential` and `deleteSessionCredential` so silent no-ops cannot succeed. Because Windows resolves bare `powershell.exe` from the application directory (`${NL_PATH}`) before searching `PATH`, place `Tegimen.exe` in a dedicated writable folder free of untrusted executables.
- **Allowed Native APIs (`nativeAllowList`)**: `app.exit`, `clipboard.writeText`, `filesystem.copy`, `filesystem.move`, `filesystem.readFile`, `filesystem.remove`, `filesystem.writeFile`, `os.execCommand`, `os.showOpenDialog`, `os.showSaveDialog`, and `window.print`.

### Application Content Security Policy

Tegimen enforces a strict non-`'unsafe-inline'` Content Security Policy across the application UI:

    default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self' ws://127.0.0.1:* ws://localhost:* [http://127.0.0.1](http://127.0.0.1):* http://localhost:*; font-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'

## Runtime Integrity & Anti-Tamper Posture

- **Immutable Core Module Binding**: `window.TegimenCore` is exposed through `Object.freeze` and `Object.defineProperty` with `writable: false` and `configurable: false`, blocking runtime monkey-patching or silent API substitution.
- **Cryptographic & Memory Hygiene Guards**: Passphrase verification uses constant-time byte comparison against a domain-separated SHA-256 key verifier; transient passphrase bytes, derived raw key buffers, plaintext buffers, and Win32 credential memory buffers are explicitly zeroized in `finally` blocks.
- **Centralized Error Sanitization & Bounded UI Surfaces**: `formatRuntimeError` in `vault-core.js` maps `NE_OS_CMDNALW` cleanly, strips raw shell command echoes, `-EncodedCommand` Base64 payloads, long Base64 blobs, and control characters, and caps messages at `180` characters. Defensive `.toast` vertical bounds and wrapping in `styles.css` prevent runtime or credential errors from flooding the viewport or `Passphrase & Session` status text.
- **Strict Schema & Resource-Exhaustion Guards**: All decrypted payloads pass strict structural validation (`validateAndNormalizeVault`) with duplicate entry and item ID neutralization (`allocateUniqueId`). External inputs enforce hard ceilings: `8 MB` maximum `TEG1:` Recovery Code text length, `16 MB` decompression cap on `deflate-raw` streams, and `32 MB` maximum `.enc` import file size.
- **UI State Isolation, Verified Wipe & Plaintext Scrubbing**: Both manual locking (`lockVault`) and permanent reset (`clearVaultData`) are re-entrancy-locked across `locking`, `clearing`, and `closing`, freeze UI shells via HTML `inert` during async transitions, cancel pending debounced saves, scrub all sensitive DOM inputs, re-mask passphrase visibility toggles, clear in-memory state and `#print-sheet` before async credential deletion, and clear rendered print DOM immediately after printing via the `window` `afterprint` lifecycle. Because Neutralinojs `NE_FS_REMVERR` does not distinguish missing files from locked or access-denied files, `clearVaultData` actively verifies post-deletion absence across `tegimen.enc`, `tegimen.enc.bak`, and `tegimen.enc.tmp` before resetting to Create Vault, resyncing disk state and surfacing a sanitized error if any file remains.
- **Binary Identity & Build Hygiene**: `neutralino.config.json` disables the WebView DevTools inspector (`enableInspector: false`), disables runtime log files (`logging.enabled: false`, `writeToLogFile: false`), and declares explicit Windows PE identity metadata (`applicationName`, `description`, `author`, `copyright`, `applicationIcon`, `version`) using neutral open-source attribution (`Tegimen Developers`). Release builds should be verified in a fresh folder to avoid stale Windows `MuiCache` entries and confirm proper `File description` and `Product name` branding.

## Backup, Recovery & Read-Only Exports

### Lossless Encrypted Backups (Windows Recovery)

- **Recovery Codes (`TEG1:`)**: Copies an `AES-256-GCM` encrypted, `deflate-raw` compressed, Base64url-encoded vault string to your clipboard (`8 MB` input ceiling and `16 MB` decompression cap on restore).
- **Encrypted `.enc` Backups**: Export and import standalone `.enc` files (`32 MB` import ceiling). Restoring a backup supports files encrypted under a different passphrase than your currently unlocked vault.
- **Cross-Drive Sandbox Fallback**: If you export to or import from a drive outside `${NL_PATH}` and `${NL_OSHOMEPATH}`, Tegimen falls back to browser Blob download or a fresh-gesture WebView file picker.

### Read-Only Copies (Android / iPhone / Printing)

- **Offline `.html`**: Self-contained zero-JavaScript HTML snapshot enforcing `default-src 'none'; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'` with a built-in ink-safe print stylesheet.
- **Print / Save PDF**: Ink-safe black-on-white `@media print` layout; rendered print DOM is automatically cleared after printing.
- **Markdown (`.md`)** and **Plain Text (`.txt`)**: Clean portable exports of all vault entries with newline-sanitized table cells and list items.

> [!WARNING]
> Read-only exports (`.html`, PDF, `.md`, `.txt`) are **unencrypted**. Store and delete exported copies carefully.

## Explicit Non-Goals

Tegimen is intentionally scoped to stay lean, auditable, and strictly offline. The following are out of scope by design:

- **Not a password manager** (no browser autofill, TOTP, or credential-vault workflows).
- **No native Android or iOS app** (phone viewing uses read-only offline exports).
- **No cloud sync, user accounts, or online services**.
- **No online movie/media lookup** (no TMDB/OMDb API calls and no bundled movie database).
- **No OCR, voice-to-text, or stylus/handwriting features**.

## Quick Start (Portable Windows Release)

1. Download `Tegimen.exe` from the **Releases** page.
2. Place `Tegimen.exe` in a dedicated writable folder of your choice (for example, `D:\Apps\Tegimen\`).
3. Run `Tegimen.exe` and create your master passphrase.

**Requirements:** Windows 10/11 (x64) with Microsoft Edge WebView2 Runtime (preinstalled on Windows 11).

### Local Vault Files

Tegimen stores your encrypted vault beside `Tegimen.exe`:

| File | Purpose |
| --- | --- |
| `tegimen.enc` | Primary encrypted vault |
| `tegimen.enc.bak` | Automatic encrypted snapshot of the previous healthy save |
| `tegimen.enc.tmp` | Temporary staging file used during atomic writes (removed via best-effort non-fatal `filesystem.remove` cleanup after overwrite-copy fallback on Windows, and deleted alongside `tegimen.enc` and `tegimen.enc.bak` by **Clear Data**) |

> [!NOTE]
> Because `Tegimen.exe` is an unsigned independent open-source binary, Windows SmartScreen may display a warning on first launch. You can inspect the full source code and build the executable yourself using the steps below.

## Build From Source

### Prerequisites

- Windows 10/11 (x64) with Microsoft Edge WebView2 Runtime
- [Node.js](https://nodejs.org/) (LTS recommended; verified on Node.js `v26.15.0` 'Lithium' LTS / npm `11.21.3`)
- Neutralinojs CLI (`@neutralinojs/neu`)

Open a standard (non-Admin) Command Prompt (`cmd`) in the repository root and run the following steps.

#### 1. Install the Neutralinojs CLI

Install `@neutralinojs/neu` globally (or prefix every `neu` command below with `npx @neutralinojs/neu`):

    npm install -g @neutralinojs/neu

#### 2. Fetch Pinned Neutralinojs `v6.11.0` Runtime & Client Library

Downloads the pinned `v6.11.0` binaries and `resources/js/neutralino.js` (without global install: `npx @neutralinojs/neu update`):

    neu update

#### 3. Run Locally to Test

Launches Tegimen directly from source (without global install: `npx @neutralinojs/neu run`):

    neu run

#### 4. Build the Standalone Portable Windows Executable

Injects all application resources directly into the platform binaries with no external `resources.neu` file and embeds Windows icon and PE metadata (`applicationName`, `description`, `author`, `copyright`, `applicationIcon`, `version`) from `neutralino.config.json` (without global install: `npx @neutralinojs/neu build --embed-resources --clean`):

    neu build --embed-resources --clean

The standalone Windows x64 executable is generated at `dist\Tegimen\Tegimen-win_x64.exe`. For GitHub Releases, rename `dist\Tegimen\Tegimen-win_x64.exe` to `Tegimen.exe` and upload only that standalone Windows binary.

#### 5. Verify Windows Executable Metadata (and Optional PE Patching Fallback)

1. Copy the renamed `Tegimen.exe` into a fresh folder before testing—Windows caches previous executable display names per file path in `MuiCache`, so running an updated binary from an older folder can show stale text.
2. Right-click `Tegimen.exe` -> **Properties** -> **Details** and confirm **File description** reads `Tegimen`, **Product name** reads `Tegimen`, **File version** / **Product version** reads `1.0.1`, and **Copyright** reads `Copyright (c) 2026 Tegimen Developers`.
3. Launch `Tegimen.exe` and confirm both **Task Manager** and the **Taskbar right-click menu** display `Tegimen` (not `A Neutralinojs application`) alongside the Tegimen icon.

**Fallback (only if an older `@neutralinojs/neu` CLI still leaves `A Neutralinojs application` in PE metadata):** Update the CLI with `npm install -g @neutralinojs/neu@latest` and re-run Step 4 as the primary supported fix. If manual PE resource patching is still required, prefer the actively maintained `resedit` ecosystem (`resedit` / `resedit-js-cli`); `electron/rcedit` was archived read-only on `06/04/2026`, though existing local `rcedit` installs can still patch the binary directly:

    rcedit "Tegimen.exe" --set-version-string "FileDescription" "Tegimen" --set-version-string "ProductName" "Tegimen" --set-version-string "CompanyName" "Tegimen Developers" --set-version-string "LegalCopyright" "Copyright (c) 2026 Tegimen Developers" --set-file-version "1.0.1.0" --set-product-version "1.0.1.0"

## Project Structure

    .
    ├── neutralino.config.json      # Neutralinojs v6.11.0 identity metadata, window, CLI, and sandbox config
    ├── resources/
    │   ├── index.html              # Strict-CSP markup, views, and native <dialog> modals
    │   ├── styles.css              # Theme tokens, typography, responsive & print styles
    │   ├── vault-core.js           # Web Crypto, TEG1 codes, atomic queue, WinCred, exports
    │   ├── app.js                  # UI controller, DOM rendering, events, lifecycle
    │   ├── icons/
    │   │   └── appIcon.png         # 512x512 application icon
    │   └── js/
    │       └── neutralino.js       # Neutralinojs v6.11.0 client library (fetched via neu update)
    ├── README.md
    └── LICENSE                     # GNU AGPL-3.0

## License & Upstream Third-Party Notices

### Tegimen License (GNU AGPL-3.0)

Tegimen—including all authored Tegimen source files and the combined `Tegimen.exe` executable distributed under Releases—is licensed strictly under the **GNU Affero General Public License v3.0 (GNU AGPL-3.0)** by **Tegimen Developers**. See the [LICENSE](LICENSE) file in this repository for the complete terms.

### Upstream Third-Party Runtime Notices (Attribution Only)

The notices below apply exclusively to upstream third-party runtime components bundled when building or distributing `Tegimen.exe`. Retaining these upstream copyright and license notices is required by those upstream licenses and does **not** relicense Tegimen itself away from GNU AGPL-3.0:

- **Neutralinojs** (runtime binary, CLI, and `neutralino.js` client library) — Copyright (c) 2021–2025 Neutralinojs and contributors. Released upstream by the Neutralinojs project under the **MIT License** (a permissive license compatible with inclusion inside a GNU AGPL-3.0 release provided upstream notices are retained).
- **Bundled Upstream C/C++ Libraries** — Official Neutralinojs runtime binaries incorporate upstream open-source libraries (including `webview`/WebView2 bindings, `nlohmann/json`, `cpp-httplib`, `websocketpp`, Mbed TLS under Apache-2.0, `portable-file-dialogs`, `clip`, `asio`, `efsw`, `libtrashcan`, and `postject`) under their respective upstream permissive licenses.
- **Official Upstream Neutralinojs Repository & Full Upstream License Texts**: [github.com/neutralinojs/neutralinojs](https://github.com/neutralinojs/neutralinojs) · [Neutralinojs LICENSE](https://github.com/neutralinojs/neutralinojs/blob/main/LICENSE)