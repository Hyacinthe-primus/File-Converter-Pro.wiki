# Roadmap

See [ROADMAP.md](https://github.com/Hyacinthe-primus/File_Converter_Pro/blob/main/ROADMAP.md) for the full planned feature list.

**Recently shipped:**

- **OpenDocument conversions**: ODT → DOCX, ODS → XLSX, ODP → PPTX, and ODT/ODS/ODP → PDF with COM → LibreOffice → native fallback chains
- **OpenDocument preview**: native ODT/ODS/ODP rendering in the preview dialog, with a LibreOffice fallback
- **Frequent-configuration templates**: configurations used repeatedly are promoted to `[Auto]` templates automatically (no duplicates, capped per type)
- **Automatic temp file cleanup**: temp files cleaned on app close and at batch start
- **Backup before conversion**: optional `.bak` copy before each conversion via `shutil.copy2`
- **Custom theme support for Advanced Conversions**: fully QSS-driven, instant theme switching via `theme_changed` signal
- **LogoLabel theme fix**: logo color updates immediately on theme switch, no restart needed
- **Faster image pipeline**: VTracer raster → SVG, parallel OCR merge with scanlayer, and content-based HEIC/AVIF detection
- **Turkish localization**: installer and in-app language
- **Searchable PDFs (OCR)**: images → PDF with a selectable/searchable text layer, powered by the bundled **scanlayer** library on top of **Tesseract**. Per-conversion OCR checkbox with plain-image fallback, and automatic/manual orientation. See [Supported Formats](Supported-Formats) and [How To Use](How-To-Use)
- **Full 3×3 batch conversion**: any mix of DOCX / PDF / images → **PDF**, **DOCX**, or **PNG**, with per-input engine routing and reliable success/failure reporting
- **PDF → DOCX cascade**: Word COM → LibreOffice CLI → native fitz fallback (text + tables + embedded images), fixing empty DOCX output for image-heavy PDFs
- **Theme-aware merge dialogs**: the PDF and Word merge order dialogs now match the light/white theme (previously always dark-styled)
- **Numbered file list**: files are displayed as `1. name_of_file` for a clear conversion order
- **Merge success messages fixed**: `pdf_merge_success` / `word_merge_success` / `images_merged_success` templates now use plain `{time}` placeholders (crash-safe formatting)
- **Custom themes**: import `.fctheme` themes from Settings.
- **External binary config**: all external tools (ffmpeg, Ghostscript, ImageMagick…) now resolve through one centralized lookup. PATH → app-local → common dirs → `src/config/external_binaries.conf`
- **Automated test suite**: 350 tests covering conversion engines, fallback chains, architecture, OpenDocument conversions, custom themes, and cross-platform compatibility

**Upcoming highlights:**

- **User profiles**: multiple independent profiles on the same machine
- **Extended system notifications**: covering long-running batch conversions
- **Dashboard upgrades**: period comparison, achievement timeline, PDF export
- **Plugin system**: add custom converters via external Python scripts
- **Local REST API**: integrate conversions into scripts and automation workflows
