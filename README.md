<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/wordmark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/wordmark.png">
    <img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/wordmark.png" alt="Paperbat logo" width="760">
  </picture>
</p>

<p align="center"><b>A free, offline PDF editor built in pure Rust. Comes as a desktop app, a CLI, and a 23-tool MCP server.</b></p>

<p align="center">
  <a href="https://github.com/TargetZero1/paperbat/releases/latest"><img src="https://img.shields.io/github/v/release/TargetZero1/paperbat?color=e5484d&amp;label=release" alt="Release"></a>
  <img src="https://img.shields.io/badge/unsafe_code-forbid-34d399" alt="forbid unsafe_code">
  <img src="https://img.shields.io/badge/offline-zero%20telemetry-22c55e" alt="Offline, zero telemetry">
  <img src="https://img.shields.io/badge/Rust-2024%20Edition-e05a3a" alt="Rust 2024">
  <img src="https://img.shields.io/badge/Windows%20Installer-6.30%20MB-38bdf8" alt="6.30 MB installer">
  <img src="https://img.shields.io/badge/languages-21-a855f7" alt="21 languages">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License">
</p>

<p align="center">
  <a href="#why-i-built-it">Why Paperbat</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#speed-and-footprint">Benchmarks</a> ·
  <a href="#install">Install</a> ·
  <a href="#whats-inside">Tools</a> ·
  <a href="#security-and-privacy">Security</a> ·
  <a href="#building-from-source">Build</a>
</p>

<p align="center">
  Windows Scoop (live) <code>scoop bucket add paperbat https://github.com/TargetZero1/paperbat &amp;&amp; scoop install paperbat/paperbat</code><br>
  Windows Winget (PR open) <code>winget install TargetZero1.Paperbat</code><br>
  Linux AppImageHub (live) or grab binaries straight from <a href="https://github.com/TargetZero1/paperbat/releases/latest"><b>the latest GitHub release</b></a>
</p>

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/images/paperbat-home.png" alt="Paperbat home screen showing pinned tools, offline templates, and recent PDFs" width="100%">
  <br>
  <sub>Home screen with pinned tools, offline templates, PDF Spaces, and recent files.</sub>
</p>

---

<table>
<tr>
<td width="33%" valign="top">

### Edit the actual PDF
Click existing text or images on a page to change wording, font, weight, color, size, or position inside the real PDF content stream. No white coverup boxes, and you still get full Undo/Redo and document-wide Find &amp; Replace.

</td>
<td width="33%" valign="top">

### Everything stays on your machine
Offline OCR, PKCS#12 certificate signing, photo signature cutouts, Word/Markdown/HTML exports, print preflight, visual diff, redaction, Bates numbering, and AES-256 encryption all run locally with no accounts or cloud uploads.

</td>
<td width="33%" valign="top">

### Built for people and scripts
One safe Rust core powers the 6.3 MB Tauri 2 + Leptos WASM desktop app, a 36-command CLI, and a 23-tool stdio MCP server for AI agents. No Electron, no Node.js, no TypeScript, and no PDFium DLLs.

</td>
</tr>
</table>

---

## Why I built it

Most free PDF tools let you view, merge, and draw a sticky note, then lock real editing, conversion, redaction, and signing behind monthly subscriptions or web uploaders. I wanted something fast and small that runs completely offline and handles the boring everyday PDF work without nagging for a login.

On the editing side, clicking any text block lets you edit it directly in the content stream with a dockable formatting toolbar, system TrueType font fallback, and proper Arabic/RTL shaping. Embedded images can be resized, swapped, or removed cleanly, and pasting screenshots with `Ctrl+V` drops them straight onto the page.

For scanned documents, Paperbat supports offline OCR through Tesseract, native Windows OCR, or the pure-Rust `ocrs`/`rten` engine. It extracts reading-order text (including RTL column repair for Arabic and Hebrew) and writes a searchable invisible text layer back into the PDF without bloating file size.

When you need to sign or lock a file, you can draw or type a signature, lift ink off a photo of your handwritten signature, sign with `.p12`/`.pfx` digital certificates (RSA, P-256, P-384), fill AcroForms, encrypt with AES-256, strip hidden metadata, or permanently redact underlying text and images from the content stream.

There is also a proper Print Studio (with Print Current View vector cropping), Windows WIA and Linux SANE scanning, a customizable Home screen with pinned tools, a 4-tab Settings window with optional system tray control, 21 languages (including RTL Arabic, Persian, and Kurdish Sorani), and native exports to Word (`.docx`), Markdown, HTML, and PNG/JPEG without needing LibreOffice or Python.

---

## Screenshots

Every screenshot comes from the real Tauri 2 + pure-Rust Leptos WASM interface rendering PDFs through `hayro`. You can regenerate them yourself with [`docs/capture_screenshots.py`](docs/capture_screenshots.py).

<p align="center">
  <img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/images/paperbat-studio.png" alt="Paperbat document studio with a rendered PDF page and preflight audit panel" width="100%">
  <br>
  <sub>Document studio with continuous scrolling, floating quick actions, comments panel, and live print preflight audit.</sub>
</p>

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/images/paperbat-organize.png" alt="Organize pages grid with multi-selected pages and bulk actions"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/images/paperbat-alltools-light.png" alt="Light theme showing the searchable All Tools directory with pin toggles"></td>
</tr>
<tr>
<td align="center"><sub>Organize Pages grid with drag reordering, rotate, insert from file, scan, and bulk actions.</sub></td>
<td align="center"><sub>Light theme with the searchable 38-tool directory and pin buttons for Home.</sub></td>
</tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/images/paperbat-settings.png" alt="Paperbat 4-tab settings modal showing theme, tray, and language options" width="88%">
  <br>
  <sub>Settings window with System/Dark/Light themes, system tray toggles, viewer and print defaults, and 21 languages.</sub>
</p>

---

## Speed and footprint

<p align="center">
  <img src="https://raw.githubusercontent.com/TargetZero1/paperbat/main/docs/speed.gif" width="760" alt="Benchmark chart of Paperbat CLI operations">
</p>

Timing numbers below are end-to-end CLI runs (process startup, PDF parse, and writing output), median of 3 runs after a warm-up on Windows 11 x64. You can reproduce them with [`docs/bench.ps1`](docs/bench.ps1) and regenerate the chart using [`docs/speed_chart.py`](docs/speed_chart.py). File sizes are from the shipped `v1.1.6` builds.

| Item | Size or time | Details |
| :--- | :---: | :--- |
| Windows NSIS installer | 6.30 MB | Includes `.pdf` file association, tray, 21 languages, opt-in updater |
| Windows MSI installer | 8.11 MB | Standard Windows Installer package |
| Windows portable desktop | 15.11 MB | Single `.exe`, runs from any folder or USB drive |
| Windows CLI + MCP server | 12.62 MB | Includes optional pure-Rust `ocrs`/`rten` OCR engine |
| Linux AppImage (Ubuntu 22.04+) | 85.03 MB | `GLIBC 2.35` compatible, `.zsync` delta updates, on AppImageHub |
| Linux `.deb` package | 8.77 MB | Debian and Ubuntu package |
| Linux CLI + MCP server | 6.32 MB | Standalone `x86_64` tarball with offline OCR |
| Extractive summary (10 pages) | 14.6 ms | Local TF scoring, no API keys |
| Export 10 pages to Markdown | 15.9 ms | Clean page-headed `.md` output |
| Inspect and preflight (10 pages) | 16.5 ms | Checks fonts, image DPI, encryption, 0 to 100 score |
| Export 10 pages to Word (`.docx`) | 17.3 ms | Pure-Rust OOXML zip builder |
| Compress / AES-256 encrypt (10 pages) | 18.4 / 20.6 ms | Image downsampling and PDF 2.0 AES-256 |
| Merge 15 pages (10 + 5 PDFs) | 22.1 ms | Keeps page tree and resources intact |
| Render page to 150 DPI PNG | 34.6 ms | Pure-Rust `hayro` CPU rasterizer |

---

## Install

### Package managers

Windows Scoop bucket (live now)

```powershell
scoop bucket add paperbat https://github.com/TargetZero1/paperbat
scoop install paperbat/paperbat
```

Windows Winget (`microsoft/winget-pkgs#517532` is green and waiting for moderator merge)

```powershell
winget install TargetZero1.Paperbat
```

Linux AppImageHub already lists Paperbat with `.zsync` delta updates. Packaging manifests for Chocolatey, AUR, and Flatpak live inside [`packaging/`](packaging/) if you prefer to install or maintain them there.

### Direct downloads (`v1.1.6`)

Grab packages from the [latest GitHub release](https://github.com/TargetZero1/paperbat/releases/latest). Every release ships a `SHA256SUMS.txt` file so you can check integrity after downloading.

| Platform | File | Size |
| :--- | :--- | :---: |
| Windows installer | `Paperbat_1.1.6_x64-setup.exe` | 6.30 MB |
| Windows MSI | `Paperbat_1.1.6_x64_en-US.msi` | 8.11 MB |
| Windows portable | `Paperbat-Portable.exe` | 15.11 MB |
| Windows CLI + MCP | `paperbat-cli.exe` | 12.62 MB |
| Linux AppImage | `Paperbat_1.1.6_amd64.AppImage` | 85.03 MB |
| Linux Debian/Ubuntu | `Paperbat_1.1.6_amd64.deb` | 8.77 MB |
| Linux CLI + MCP | `paperbat-cli-x86_64-unknown-linux-gnu.tar.gz` | 6.32 MB |

Verify on Windows with PowerShell using `Get-FileHash .\Paperbat_1.1.6_x64-setup.exe -Algorithm SHA256`, or on Linux with `sha256sum -c SHA256SUMS.txt --ignore-missing`.

Prebuilt macOS `.dmg` releases for Apple Silicon and Intel are tracked in [#15](https://github.com/TargetZero1/paperbat/issues/15). Until a Mac release host is wired up, macOS users can run [`scripts/build-macos.sh`](scripts/build-macos.sh), which detects arm64 and x86_64 automatically and refuses Rosetta shells.

### MCP setup for AI agents

The MCP server is opt-in, opens no network ports, and talks only over stdin/stdout while your agent is running.

With Claude Code

```sh
claude mcp add --scope user paperbat -- /path/to/paperbat-cli.exe mcp --read-root /path/to/pdfs --write-root /path/to/pdfs/out
```

With Claude Desktop, Cursor, Codex, or other stdio MCP clients

```json
{
  "mcpServers": {
    "paperbat": {
      "command": "/path/to/paperbat-cli.exe",
      "args": [
        "mcp",
        "--read-root", "/path/to/pdfs",
        "--write-root", "/path/to/pdfs/out"
      ]
    }
  }
}
```

---

## Security and privacy

People put tax returns, contracts, IDs, and medical forms into PDF editors, so Paperbat keeps everything local by default. Full details live in [`SECURITY.md`](SECURITY.md).

`crates/pdf-core`, `apps/cli`, and `apps/desktop/src-tauri` all compile with `#![forbid(unsafe_code)]`, and there are no C/C++ PDFium or Poppler libraries inside the binaries. Release builds turn on `overflow-checks`, fat LTO, stripping, `panic = "abort"`, and `--remap-path-prefix` so local paths and debug info stay out of shipped executables.

The desktop WebView uses a strict offline CSP (`connect-src 'self' ipc: http://ipc.localhost`). Update checking is opt-in and off by default, talks only to `github.com/TargetZero1/paperbat`, and checks every downloaded installer against `SHA256SUMS.txt` before launching an in-place upgrade. Saves are atomic (temp file then rename), and session temp folders are cleaned up when the app exits.

When running `paperbat mcp`, you can sandbox agent access with these flags.

| Flag | Default | What it does |
| :--- | :---: | :--- |
| `--read-root <DIR>` | optional, repeatable | Locks every input read inside allowed folders (blocks `..` and symlink escapes) |
| `--write-root <DIR>` | optional, repeatable | Locks every output write inside allowed folders |
| `--read-only` | `false` | Hides and blocks mutating tools (allows inspection and text-only OCR) |
| `--max-file-mb <N>` | `100` | Rejects oversized input files before loading them into memory |

---

## What's inside

### 38 desktop tools

| Group | Included tools |
| :--- | :--- |
| Editing and markup | Edit PDF text and images in place, Find &amp; Replace, Add Text, Sticky Notes, Highlights, Freehand Draw, Stamps, Diagonal Watermarks, Insert Image (plus `Ctrl+V` paste) |
| Create and convert | Export to Word (`.docx`), Markdown (`.md`), HTML (`.html`), PNG/JPEG, Plain Text, Images to PDF, Scan to PDF (Windows WIA / Linux SANE), Offline OCR, 8 built-in offline templates |
| Organize pages | Organize Pages Grid (drag reorder, rotate, duplicate, delete, extract), Combine/Merge, Split, Burst, Compress (`light`, `balanced`, `extreme`), Crop margins, Insert blank page, Insert pages from PDF/Word/image, Headers/Footers/Bates numbering |
| Sign and protect | Draw/Type Signature Studio (`/SMask`), Photo signature cutout, PKCS#12 `.p12`/`.pfx` certificate signing and verification, AcroForm filler, AES-256 protect, Unlock, true content-stream Redaction, Sanitize metadata |
| Review and inspect | Visual Compare (pixel diff + text diff), Print Preflight (`0` to `100` score), Bookmarks viewer, Comments review panel, PDF Spaces cross-file search, Quick extractive summary |

### PDF encryption permissions

The `protect` command accepts `--no-print`, `--no-copy`, `--no-modify`, `--no-annotate`, `--no-fill-forms`, `--no-assemble`, and `--no-high-quality-print`. Omitting these flags keeps the permissive defaults. PDF permission flags are advisory and depend on viewer enforcement; they are not DRM and cannot guarantee that content will not be extracted.

### 23 MCP tools

| Group | Tools |
| :--- | :--- |
| Read and inspect | `pdf_inspect` `pdf_extract_text` `pdf_render_page` `pdf_bookmarks` `pdf_summary` `pdf_preflight` `pdf_compare` |
| Organize and edit | `pdf_merge` `pdf_split` `pdf_burst` `pdf_compress` `pdf_crop` `pdf_bates` `pdf_insert_blank` `pdf_insert_image` |
| Forms, OCR, privacy | `pdf_list_forms` `pdf_fill_forms` `pdf_sanitize` `pdf_ocr` |
| Create and export | `pdf_from_images` `pdf_export_docx` `pdf_export_md` `pdf_export_html` |

### 36 CLI subcommands

```sh
paperbat sample -o demo.pdf --pages 10
paperbat inspect demo.pdf --json
paperbat text demo.pdf --pages "1-3, 5"
paperbat search demo.pdf "invoice"
paperbat preflight demo.pdf --json
paperbat protect input.pdf --password "secret" -o protected.pdf --no-print --no-copy
paperbat summary demo.pdf --max-points 5
paperbat ocr scan.pdf -o searchable.pdf --lang auto --dpi 300
paperbat export-docx demo.pdf -o demo.docx
paperbat export-md demo.pdf -o demo.md
paperbat export-html demo.pdf -o demo.html
paperbat to-images demo.pdf -o ./pages --dpi 150
paperbat from-images -o album.pdf a.png b.jpg
paperbat merge -o combined.pdf a.pdf b.pdf
paperbat split demo.pdf --pages "1-2, 5" -o subset.pdf
paperbat burst demo.pdf --pages-per-chunk 2 -o ./chunks
paperbat rotate demo.pdf --degrees 90 -o rotated.pdf
paperbat compress heavy.pdf -o small.pdf --preset balanced
paperbat crop demo.pdf --top 0.05 --bottom 0.05 -o cropped.pdf
paperbat bates demo.pdf --prefix "EXH-" --page-numbers -o bates.pdf
paperbat watermark demo.pdf -t "CONFIDENTIAL" -o marked.pdf
paperbat sign demo.pdf --signature sig.png -o signed.pdf
paperbat cut-signature photo.jpg -o sig.png
paperbat create-id --name "Alex Rivera" -o id.p12 -p pass
paperbat sign-cert demo.pdf --id id.p12 -p pass -o cert-signed.pdf
paperbat signatures cert-signed.pdf --json
paperbat insert-blank demo.pdf --after 1 -o plus.pdf
paperbat insert-file demo.pdf --file add.docx --after 1 -o merged.pdf
paperbat insert-image demo.pdf --image logo.png -o img.pdf
paperbat protect demo.pdf -p secret -o locked.pdf
paperbat unlock locked.pdf -p secret -o unlocked.pdf
paperbat sanitize demo.pdf -o clean.pdf
paperbat compare v1.pdf v2.pdf --page 1 --diff-output diff.png
paperbat bookmarks demo.pdf --json
paperbat forms demo.pdf --json
paperbat fill-forms form.pdf --field Name=Alice -o filled.pdf
paperbat mcp
```

---

## Shortcuts and desktop feel

Paperbat sticks close to standard Acrobat shortcuts so your muscle memory transfers right away.

| Shortcut | Action | Shortcut | Action |
| :--- | :--- | :--- | :--- |
| `Ctrl+K` | Command palette | `Ctrl+,` / `Cmd+,` | Open Settings |
| `Ctrl+O` | Open PDF | `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save As | `Ctrl+F` | Search document |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / Fit | `Ctrl+Shift+Plus` / `Minus` | Rotate CW / CCW |
| `V` / `H` | Select / Hand pan | `T` / `U` / `S` / `D` | Text / Highlight / Note / Draw |
| `←` / `→` or `PgUp` / `PgDn` | Previous / Next page | `Home` / `End` | First / Last page |
| `Ctrl+V` / `Cmd+V` | Paste image onto page | `Ctrl+W` / `?` | Close tab / Shortcuts sheet |

The UI runs in 21 languages (`en`, `fr`, `es`, `de`, `id`, `pt`, `it`, `nl`, `pl`, `ru`, `uk`, `tr`, `vi`, `ja`, `ko`, `zh`, `hi`, `ar`, `fa`, `ckb`, `kmr`) loaded lazily from flat JSON packs, with RTL support for Arabic, Persian, and Kurdish Sorani plus custom `.json` pack import. You can switch between System, Dark Studio, and Light Paper themes, hide the system tray icon or turn off close-to-tray in Settings, drag PDFs or images right onto the window, and recover unsaved sessions after a crash.

---

## Architecture

Everything shares one safe Rust core crate so the desktop app, CLI, and MCP server stay consistent.

```mermaid
flowchart LR
    subgraph Surfaces
        UI["Desktop Studio<br/>Tauri 2 + Leptos WASM"]
        CLI["paperbat CLI<br/>36 subcommands"]
        MCP["MCP Server<br/>23 stdio tools"]
    end

    subgraph Core["crates/pdf-core (forbid unsafe_code)"]
        R["hayro 0.10<br/>Pure-Rust rendering"]
        E["lopdf 0.48<br/>Editing, signing, AES-256"]
        X["Tools and exporters<br/>OCR, docx/md/html, diff, preflight"]
    end

    UI --> Core
    CLI --> Core
    MCP --> Core
```

```text
paperbat/
├── crates/pdf-core/           Shared pure-Rust PDF engine
├── apps/cli/                  CLI binary and 23-tool stdio MCP server
├── apps/desktop/src-ui/       Pure-Rust Leptos WASM UI (21 JSON locales)
├── apps/desktop/src-tauri/    Tauri 2 native shell, tray, printing, updater
├── packaging/                 Winget, Scoop, Chocolatey, AUR, Flatpak manifests
├── scripts/                   macOS build helper and AppImage zsync repackager
└── docs/                      Benchmarks, chart generator, screenshot script
```

---

## Building from source

Requires Rust 1.94+ (Edition 2024). No Node.js or npm needed.

```sh
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace --no-fail-fast

rustup target add wasm32-unknown-unknown
cargo install trunk tauri-cli
cd apps/desktop/src-tauri
cargo tauri dev
cargo tauri build
```

---

## What's next

Right now we are working on optional Arabic-script offline OCR using PaddleOCR PP-OCRv5 models inside our `rten` path ([#43](https://github.com/TargetZero1/paperbat/issues/43)), plus prebuilt macOS `.dmg` releases for Apple Silicon and Intel ([#15](https://github.com/TargetZero1/paperbat/issues/15)). Community roadmap ideas like bookmark editing, table/Excel export, expanded annotations, and better PDF-to-Word fidelity are being tracked in [#44](https://github.com/TargetZero1/paperbat/issues/44).

If you want to pitch in, check [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CHANGELOG.md`](CHANGELOG.md).

---

## Star history

<a href="https://star-history.com/#TargetZero1/paperbat&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=TargetZero1/paperbat&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=TargetZero1/paperbat&type=Date">
    <img alt="Star history chart" src="https://api.star-history.com/svg?repos=TargetZero1/paperbat&type=Date" width="600">
  </picture>
</a>

---

## License

MIT. See [LICENSE](LICENSE). Not affiliated with Adobe Inc. Adobe and Acrobat are registered trademarks of Adobe Inc.

## Android community port

An ARM64 Android build of Paperbat is maintained in this repository on the `android-port` branch. It adapts the shared Paperbat engine and interface for touch screens, Android document picking, safe system insets, and compact portrait/landscape layouts.

See [MOBILE.md](MOBILE.md) for installation, platform details, and the Android build workflow. This is a community-maintained port; the upstream desktop project remains at [TargetZero1/paperbat](https://github.com/TargetZero1/paperbat).
