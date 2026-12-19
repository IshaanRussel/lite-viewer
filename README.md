# Universal Viewer Lite

A lightweight browser-based file viewer for documents, media and more. Open local files without an account or file upload. Libraries are fetched only when a supported format needs them.

**Current version:** 1.0.2  
**HTML size:** 34,054 bytes (about 33.3 KiB), excluding CDN resources  
**File size limit:** 500 MiB per file; actual limits also depend on browser memory and the format.

## Getting started

1. Download `index.html` and open it in a modern browser, or host it on a static site such as GitHub Pages.
2. Choose or drop one or more files. Files open in tabs.
3. Use **Add files** to open more, or select multiple audio files to create a local playlist.

An internet connection is required to fetch format-specific libraries and web fonts. CDN failures can prevent some formats from opening. Files are read in your browser; the app does not upload them. CDN providers receive normal requests for libraries and fonts, including your IP address. Avoid opening sensitive files in untrusted or modified copies of the site.

## Features

- Continuous, lazy-rendered PDF scrolling with page navigation.
- Read-only document, text, spreadsheet and media viewing.
- Text-only PowerPoint slide previews.
- Local audio playlist with previous and next controls.
- Quick note with `.txt` download; notes are not automatically saved.
- Theatre mode, light and dark themes, and three font choices. Dark mode is the default for new visitors.
- A hexadecimal preview of up to the first 64 KiB for unsupported binary files.

## Supported formats

Support depends on the browser and installed media codecs. Some formats have intentionally limited previews.

| Category | Extensions | Notes |
| --- | --- | --- |
| PDF | `pdf` | Continuous scrolling and page navigation |
| Word | `docx` | Converted to sanitized HTML; images and some formatting are omitted |
| PowerPoint | `pptx` | Text only; layouts, images and animations are not reproduced |
| Spreadsheets | `xlsx`, `xls`, `xlsb`, `ods` | Preview up to 2,000 rows and 100 columns per sheet |
| Archives | `zip` | Lists up to 2,000 entry names; no extraction |
| Markdown | `md`, `markdown` | Rendered as sanitized HTML; embedded images are omitted |
| Images | `png`, `jpg`, `jpeg`, `gif`, `webp`, `bmp`, `avif`, `ico`, `apng` | Display depends on browser support; other `image/*` files may also work |
| SVG | `svg` | Displayed as source text, not rendered as an image |
| Audio | `mp3`, `wav`, `ogg`, `oga`, `opus`, `m4a`, `aac`, `flac`, `weba` | Browser codec support varies; other `audio/*` files may work, except `.mka` |
| Video | `mp4`, `webm`, `ogv`, `mov`, `m4v` | Browser codec support varies; other `video/*` files may work, except `.mkv` |
| Text and source | `txt`, `csv`, `tsv`, `json`, `jsonl`, `xml`, `html`, `htm`, `css`, `js`, `jsx`, `ts`, `tsx`, `py`, `java`, `c`, `h`, `cpp`, `hpp`, `cs`, `go`, `rs`, `rb`, `php`, `sh`, `bash`, `yaml`, `yml`, `toml`, `ini`, `cfg`, `log`, `sql`, `diff`, `patch`, `r`, `swift`, `kt`, `lua`, `tex`, `srt`, `vtt`, `ics`, `vcf`, `m3u`, `m3u8`, `rtf` | Shown as plain text, not rendered or edited. Other `text/*` files may also work. |

MKV playback is intentionally not supported. Unknown binary formats receive a hex preview, not a full format-specific viewer.

## Notes and limitations

- This is a read-only viewer; the separate quick note creates a new text file.
- A 500 MiB file can still exhaust memory or load slowly, especially when parsing a document or archive.
- External libraries are pinned to specific versions in `index.html`. Update the URL **and** its corresponding integrity hash together, then retest affected formats. The PDF worker and web fonts load separately.
- The Anthropic Serif option uses locally installed Tiempos when available, otherwise Source Serif 4.
- The Lite build has a narrower format set than the original Universal Viewer.

## Deployment

Put `index.html` at the root of a GitHub repository and enable **Settings → Pages** for the desired branch. No build step or backend is required.

Original project: [Universal Viewer](https://github.com/ishaanrussel/universal-viewer)
