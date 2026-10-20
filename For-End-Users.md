# For End Users

No Python, no terminal, no setup beyond running an installer or extracting a zip.

> **Note:** FFmpeg is bundled with the app, so audio/video conversions work out of the box. If the app ever runs without it (e.g. when launched from source), it will show you the download command.

> ![Main window — dark mode, file list, conversion options](https://raw.githubusercontent.com/Hyacinthe-primus/File_Converter_Pro/main/previews/preview_main.png)

---

## System Requirements

| Component | Requirement |
|-----------|------------|
| **OS** | Windows 10 or Windows 11 (64-bit) |
| **RAM** | 4 GB minimum / 8 GB recommended |
| **Disk** | ~225 MB free |
| **Display** | 1280 × 720 or higher |
| **Dependencies** | None (fully self-contained) |

---

## Download & Install

### Option A: Installer *(recommended)*

Download the latest **`FileConverterPro_Setup_v1.0.7.exe`** from the [Releases](https://github.com/Hyacinthe-primus/File_Converter_Pro/releases) page and run it.

The installer:
- Supports both **English**, **French**, **Italian** and **Russian** during setup
- Runs **without administrator rights**
- Targets **64-bit Windows only** (Windows 10 / 11)
- Optionally creates a **Desktop shortcut**
- Optionally associates **`.fcproj`** project files with the app
- Offers to add a **Windows Defender exclusion** for the install folder (recommended)
Once installed, launch from the Start Menu or Desktop shortcut.

### Option B: Portable *(no install)*

Download the portable `.zip` from the [Releases](https://github.com/Hyacinthe-primus/File_Converter_Pro/releases) page, extract it anywhere, and run `FCP.exe` directly.

All settings, history, and achievements are stored in the same folder. Move the folder, everything moves with it.

> ⚠️ The portable version does not create automatic file associations for `.fcproj` files. You can still open project files via **File → Open Project** inside the app, or via **Open with → File Converter Pro**.

### Option C: One-line PowerShell install

**Installer:**
```powershell
$f="$env:TEMP\fcp.exe"; Invoke-WebRequest "https://github.com/Hyacinthe-primus/File_Converter_Pro/releases/latest/download/FileConverterPro_Setup_v1.0.7.exe" -OutFile $f; Start-Process $f "/SILENT" -Wait; Remove-Item $f
```

**Portable:**
```powershell
$z="$env:TEMP\fcp.zip"; $d="$env:USERPROFILE\Downloads\FileConverterPro"; Invoke-WebRequest "https://github.com/Hyacinthe-primus/File_Converter_Pro/releases/latest/download/File_Converter_Pro_v1.0.7.zip" -OutFile $z; Expand-Archive $z -DestinationPath $d -Force; Remove-Item $z; Start-Process explorer.exe $d
```

> Run as a regular user, no admin needed. The installer installs silently and cleans up. The portable version extracts to your Downloads folder and opens it automatically.

---

## Optional Tools

File Converter Pro works out of the box with zero dependencies. Every conversion has a built-in fallback. Installing any of these makes the app detect and use them automatically. No configuration needed.

| Tool | What it unlocks | Where to get it |
|------|----------------|-----------------|
| **Microsoft Office** | Pixel-perfect DOCX/XLSX/PPTX → PDF via COM. Required for legacy `.ppt`. | Microsoft 365 or standalone Office |
| **LibreOffice** | High-quality PPTX/XLSX → PDF when Office isn't installed. | [Download](https://www.libreoffice.org/download/download/) |
| **Pandoc** | Better TXT / RTF / EPUB → PDF quality; RTF → DOCX with proper formatting. | [Download](https://pandoc.org/installing.html) |
| **MiKTeX** | Enables Pandoc's LaTeX pipeline for best typographic output. Install alongside Pandoc. | [Download](https://miktex.org/download) |
| **wkhtmltopdf** | Best HTML → PDF rendering (full CSS, fonts, local images). | [Download](https://wkhtmltopdf.org/downloads.html) |
| **Ghostscript** | Better PDF optimization / compression (smaller files). | [Download](https://ghostscript.com/releases/gsdnld.html) |
| **Tesseract** | OCR engine used by the bundled **scanlayer** library to convert images into **searchable PDFs** (selectable/copyable text). Optional, images still convert to plain PDFs without it. | [Download](https://github.com/tesseract-ocr/tesseract) |
| **ImageMagick** | Fallback engine for PSD conversion. | [Download](https://imagemagick.org/script/download.php) |

**Quality tiers at a glance:**

```
PPTX → PDF:   PowerPoint COM  ›  LibreOffice CLI  ›  python-pptx + ReportLab
XLSX → PDF:   Excel COM       ›  LibreOffice CLI  ›  ReportLab native
TXT  → PDF:   ReportLab       ›  pypandoc  (needs Pandoc + MiKTeX for LaTeX output)
HTML → PDF:   wkhtmltopdf     ›  WeasyPrint        ›  ReportLab
RTF  → DOCX:  Word COM        ›  pypandoc          ›  striprtf + python-docx
PDF  → DOCX:  Word COM        ›  LibreOffice CLI   ›  native fitz (text + tables + images)
```

---

## Batch Conversion

Convert an entire file list at once into a single target format:

- Add any mix of DOCX, PDF, image (and TXT/RTF/XLSX/PPTX/HTML/EPUB) files
- Click **Batch Convert** and pick **PDF**, **DOCX**, or **PNG**
- Each input is routed through the best available engine (same quality tiers as single conversions)
- Results are saved to a destination folder of your choice, and the progress bar tracks the batch
- The file list shows entries as numbered items (`1. name_of_file`) so the order is always clear

> PDF → DOCX batch conversions follow **Word COM → LibreOffice → native fallback**, so even PDFs full of images (or oversized pages that Word refuses) still produce a DOCX that contains the embedded images and tables.

---

## Windows Defender & Antivirus

It is **strongly recommended** to add the File Converter Pro folder to your Windows Defender exclusion list. The installer offers to do this automatically.

**Why?** The app bundles:
- A `ffmpeg` binary (commonly flagged by heuristic scanners)
- A PyInstaller-compiled executable (another common false-positive trigger)
The app makes **no outbound network calls** during conversions. Any flag is a false positive.

**Portable version, add exclusion manually:**
```powershell
Add-MpPreference -ExclusionPath "C:\Your\Folder\FCP"
```

**If you get "application control policy blocked this file":**

> ![Unhandled error](https://raw.githubusercontent.com/Hyacinthe-primus/File_Converter_Pro/main/previews/unhandled_exception.png)

Run this in a **PowerShell terminal as Administrator**, replacing the path with yours:

```powershell
Get-ChildItem -Path "C:\Your\Folder\FCP" -Recurse | Unblock-File
```

This removes the `Zone.Identifier` mark Windows adds to downloaded files, which can prevent DLLs from loading. Note: adding a Defender exclusion alone does **not** fix this. They are separate mechanisms.

---

## Terminal Flash on Launch

When you first launch `FCP.exe`, a **black terminal window may flash briefly** before disappearing.

This is completely normal. It is caused by FFmpeg initializing. It runs no hidden scripts and makes no network calls. The GUI appears immediately after.