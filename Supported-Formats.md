# Supported Formats

> ![Format selection – document, image, audio, video tabs](https://raw.githubusercontent.com/Hyacinthe-primus/File_Converter_Pro/main/previews/preview_formats.png)

---

## Documents

| Input | Output | Engine chain |
|-------|--------|-------------|
| TXT | PDF | ReportLab → pypandoc (if Pandoc installed) |
| TXT | DOCX | Word COM → pypandoc → python-docx native |
| RTF | PDF | ReportLab native (full fidelity, no Office needed) |
| RTF | DOCX | Word COM → pypandoc → striprtf + python-docx |
| DOC / DOCX | PDF | Word COM → LibreOffice CLI → python-docx + ReportLab |
| CSV | JSON | Native |
| JSON | CSV | Native |
| XLSX | PDF | Microsoft Excel COM → LibreOffice CLI → ReportLab (auto portrait/landscape, multi-sheet) |
| XLSX | JSON | openpyxl native |
| XLSX | CSV | openpyxl native |
| PPTX | PDF | Microsoft PowerPoint COM → LibreOffice CLI → python-pptx + ReportLab + Matplotlib |
| HTML | PDF | pdfkit (wkhtmltopdf) → WeasyPrint → ReportLab |
| PDF | HTML | PyMuPDF dict-mode (flow layout, base64-embedded images) |
| EPUB | PDF | pypandoc → spine-order native (images embedded) |
| ODT | DOCX | Word COM → LibreOffice CLI → native (zip/XML) |
| ODT | PDF | Word COM → LibreOffice CLI → native (zip/XML) |
| ODS | XLSX | LibreOffice CLI → native (zip/XML) |
| ODS | PDF | Excel COM → LibreOffice CLI → native (zip/XML) |
| ODP | PPTX | LibreOffice CLI → native (zip/XML) |
| ODP | PDF | PowerPoint COM → LibreOffice CLI → native (zip/XML) |
| PDF + PDF | Merged PDF | Merge with sort order: current / name A→Z, Z→A / number ↑, ↓ / date oldest, newest first |
| DOCX + DOCX | Merged DOCX | Merge with the same sort orders as PDFs |

> **PDF → DOCX** uses a dedicated `pdf2docx` pipeline with text-only and image+text fallbacks; quality caveats are listed in [Known Limitations](Known-Limitations).

> **Batch conversion** supports a full 3×3 matrix of inputs and outputs:
>
> | Input ↓ \ Output → | PDF | DOCX | PNG |
> |---|---|---|---|
> | **DOCX / DOC** | Word COM → LibreOffice CLI → python-docx + ReportLab | Identity copy | Render via PDF (all pages) |
> | **PDF** | Identity copy | Word COM → LibreOffice CLI → native fitz (text + tables + embedded images) | One PNG per page |
> | **Images** (`.jpg` `.jpeg` `.png` `.bmp` `.gif` `.tiff` `.tif` `.webp`) | Pillow → PDF page | Image embedded in DOCX | Pillow re-encode |
> | **TXT / RTF / XLSX / PPTX / HTML / EPUB** | Engine chain (PDF targets) | Engine chain (TXT/RTF → DOCX) | Via PDF render |

> **PDF optimization / compression** (in-app feature) is powered by Ghostscript when available, with an internal fallback otherwise.

---

## Images

| Input | Output | Notes |
|-------|--------|-------|
| Image | PDF | Single image → PDF page (searchable via OCR, see below) |
| Images | PDF (merged) | Multiple images combined into one PDF (searchable via OCR, see below) |
| Image | Searchable PDF (OCR) | Single image → PDF with a selectable/searchable text layer via **scanlayer** (Tesseract) |
| Any image | PNG | EXIF preserved |
| Any image | JPEG | Max quality, EXIF preserved |
| Any image | JPG | |
| Any image | BMP | |
| Any image | WEBP | |
| Any image | HEIC | via `pillow-heif` |
| Any image | TIFF | |
| Any image | PSD | via `psd-tools` or ImageMagick |
| Any image | SVG | via VTracer |
| Any image | AVIF | via `Pillow-avif-plugin` |
| Any image | J2K | |
| Any image | DNG | via `rawpy` and ImageMagick |
| Any image | ICO | Multi-resolution icon generation |

All image conversions use Pillow at maximum quality with EXIF metadata preserved.

> **Image inputs** cover: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.tiff`, `.tif`, `.webp`, `.gif`, `.heic`, `.heif`, `.jfif`, `.avif`, `.psd`, `.svg`, `.dng`, `.j2k`, `.jp2`, `.jpx`, plus RAW camera formats (`.cr2`, `.cr3`, `.nef`, `.arw`, `.orf`, `.rw2`, `.raf`).
>
> Image formats are detected by **content**, not just by extension: HEIC/AVIF photos saved as `.png` or `.jpg` are still decoded correctly.

> **Images → PDF with OCR**: any image (or set of images) can become a **searchable PDF** with a hidden, selectable text layer (OCR via the bundled **scanlayer** / **Tesseract**). See [How To Use → OCR](How-To-Use#ocr-images--searchable-pdf) for setup and fallback behavior.

---

## Audio

| Input | Output |
|-------|--------|
| Audio | MP3 |
| Audio | WAV |
| Audio | AAC |
| Audio | OGG |
| Audio | FLAC |
| Audio | M4A |
| Video | MP3 |
| Video | WAV |
| Video | AAC |
| Video | FLAC |

> **Audio** input covers: `.mp3`, `.wav`, `.aac`, `.ogg`, `.flac`, `.m4a`

---

## Video

| Input | Output |
|-------|--------|
| Video | MP4 |
| Video | WEBM |
| Video | MOV |
| Video | MKV |
| Video | AVI |

> **Video** input covers: `.mp4`, `.webm`, `.mov`, `.mkv`, `.avi`

Audio and video conversions require a separately installed `ffmpeg` (or one configured through `external_binaries.conf`), with per-format quality presets.