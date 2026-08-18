# Known Limitations

| Area | Details |
|------|---------|
| **Windows only** | Word/Excel/PowerPoint COM automation, registry-based dark mode detection, and PyInstaller packaging are all Windows-first. macOS / Linux are not currently supported but are planned to come later. |
| **Build size** | ~225 MB compiled, inherent to Python + PySide6 + Matplotlib + pdf2docx (which pulls OpenCV) and other libraries. Trims: SFX sounds shipped as OGG, Qt translations kept for the 10 most widely spoken languages only, orphaned Qt DLLs removed. |
| **PDF → DOCX quality** | Depends on the source PDF. Scanned PDFs with no embedded text layer are only partially recoverable without an OCR tool. The native fallback preserves text, tables, and embedded images; Word COM and LibreOffice are tried first when available. |
| **PDF → DOCX page size** | Word COM refuses PDFs whose pages exceed Word's maximum supported page size (~22 in). Such files automatically fall through to LibreOffice or the native fitz fallback. |
| **`.ppt` legacy format** | Requires Microsoft Office or LibreOffice. python-pptx cannot open old binary `.ppt` files natively. |
| **No cloud / sync** | History, settings, and achievements are stored locally only, no backup, no multi-device profiles. |
| **Manual distribution** | Not on the Microsoft Store. Distributed via GitHub, Official WebSite [file-converter](https://file-converter-pro.org/) and [Itch.io](https://hyacinthe-primus.itch.io/file-converter-pro). |
| **Solo development** | Progression depends on availability outside of studies. |
