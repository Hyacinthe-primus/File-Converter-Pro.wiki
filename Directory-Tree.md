# File Converter Pro – Directory Tree

This is the complete arborescence of the project.

```
File Converter Pro/
│
├── src/                                # All Python source & runtime data
│   │
│   ├── main.py                         # Entry point — splash, single instance, CLI, drag & drop
│   ├── config.py                       # Encrypted config manager, Windows dark mode detection
│   ├── translations.py                 # i18n engine (FR/EN built-in + .lang/.json file support)
│   ├── conversion_worker.py            # Background QThread conversion worker
│   ├── advanced_conversions.py         # Extra conversion routines
│   ├── dashboard.py                    # Statistics dashboard (Matplotlib animated charts)
│   ├── database.py                     # SQLite abstraction layer
│   ├── donate.py                       # Donation dialog — kofi, animated UI, donor flag
│   ├── history.py                      # Conversion history panel
│   ├── widgets.py                      # Shared custom Qt widgets (AnimatedCheckBox, etc.)
│   ├── special_events_manager.py       # Date-aware special events (birthday, new year…)
│   ├── system_notifier.py              # Native Windows desktop notifications
│   ├── quick_check.py                  # Companion build-verification tool (Tkinter)
│   ├── daemon.py                       # Silent background daemon — watcher/scheduler tasks
│   ├── qss_helpers.py                  # Shared QSS utilities
│   ├── external_binaries.py            # Centralized lookup of external tools (ffmpeg, Ghostscript…)
│   ├── theme_manager.py                # Custom .fctheme theme handling (import, list, kind)
│   │
│   ├── app/
│   │   ├── __init__.py                 # FadingMainWindow, FileConverterApp
│   │   ├── ui.py                       # AppUIMixin — all UI construction
│   │   ├── logic.py                    # AppLogicMixin — all business logic
│   │   └── mixins/
│   │       ├── __init__.py
│   │       ├── archive_engines.py
│   │       ├── batch.py
│   │       ├── compression.py
│   │       ├── epub_optimizer.py
│   │       ├── file_management.py
│   │       ├── image_optimizer.py
│   │       ├── image_to_pdf.py
│   │       ├── media_optimizer.py
│   │       ├── office_optimizer.py
│   │       ├── optimization.py
│   │       ├── panels.py
│   │       ├── pdf_operations.py
│   │       ├── pdf_optimizer.py
│   │       ├── pdf_to_word.py
│   │       ├── project_management.py
│   │       ├── theme_language.py
│   │       ├── web_optimizer.py
│   │       └── word_to_pdf.py
│   │
│   ├── context_menu/
│   │   ├── __init__.py
│   │   ├── formats.py                  # Context menu formats
│   │   └── window.py                   # Quick Convert popup — Windows Shell Integration
│   │
│   ├── converter/
│   │   ├── __init__.py
│   │   ├── converters.py               # AdvancedConverterEngine — all format pipelines
│   │   ├── advanced_db.py              # SQLite DB for conversion stats
│   │   ├── helpers.py                  # Shared conversion helpers (ConversionResult, dst builder)
│   │   ├── html_inline.py              # HTML inline style processing
│   │   ├── registry.py                 # Conversion type registry and dispatch table
│   │   └── mixins/
│   │       ├── __init__.py
│   │       ├── document_converters.py
│   │       ├── epub_renderers.py
│   │       ├── html_renderers.py
│   │       ├── image_converters.py
│   │       ├── media_converters.py
│   │       ├── office_com.py
│   │       ├── pdf_renderers.py
│   │       ├── pptx_native.py
│   │       └── rtf_native.py
│   │
│   ├── achievements/
│   │   ├── __init__.py
│   │   ├── achievements_system.py      # Achievement definitions and unlock logic
│   │   ├── achievements_manager.py     # Persistence and state management
│   │   ├── achievements_ui.py          # Full achievements panel UI
│   │   ├── achievements_popup.py       # Animated real-time unlock pop-up
│   │   └── rank_popup.py               # Rank-up celebration dialog
│   │
│   ├── dialogs/
│   │   ├── __init__.py
│   │   ├── batch_convert_dialog.py
│   │   ├── batch_rename_dialog.py
│   │   ├── compression_dialog.py
│   │   ├── conversion_options_dialog.py
│   │   ├── merge_order_dialog.py
│   │   ├── password_dialog.py
│   │   ├── pdf_protection_dialog.py
│   │   ├── pdf_to_word_dialog.py
│   │   ├── preview_dialog.py
│   │   ├── settings_dialog.py
│   │   ├── split_dialog.py
│   │   ├── splash_screen.py
│   │   ├── terms_dialog.py
│   │   └── word_to_pdf_dialog.py
│   │
│   ├── tasks/
│   │   ├── __init__.py                 # Automation engine: Watch Folders & Scheduled Tasks
│   │   ├── ocr_helpers.py              # Headless OCR/searchable-PDF helpers for automation
│   │   ├── watcher.py                  # Folder watcher — monitors paths for new files
│   │   └── scheduler.py               # Task scheduler — triggers conversions on interval/time
│   │
│   ├── templates/
│   │   ├── __init__.py
│   │   ├── create_template_dialog.py
│   │   ├── frequent_configs.py         # Frequent-config tracking → auto templates
│   │   ├── template_editor_dialog.py
│   │   ├── template_manager.py
│   │   └── templates.py
│   │
│   ├── utils/
│   │   ├── __init__.py                 # SRC_DIR, resource_path(), get_icon_path()
│   │   ├── image_formats.py            # Content-based image detection & HEIC/AVIF decoding
│   │   ├── odf_preview.py              # Native ODT/ODS/ODP preview parsing
│   │   ├── subprocess_console.py       # Hide console windows for external tools (Windows)
│   │   ├── tesseract_console.py        # Register tesseract.exe with the console suppressor
│   │   └── translation_mixin.py
│   │
│   ├── automation/
│   │   └── example_automation.toml     # TOML rule configs for watcher & scheduler tasks
│   │
│   ├── config/
│   │   └── external_binaries.conf      # Optional path overrides for external tools
│   │
│   ├── styles/
│   │   ├── themes/
│   │   │   ├── buttons.qss
│   │   │   ├── history_calendar.qss
│   │   │   ├── history_date.qss
│   │   │   ├── window_card.qss
│   │   │   ├── dark/
│   │   │   │   ├── style.qss
│   │   │   │   ├── advanced_conversions.qss
│   │   │   │   ├── advanced_group.qss
│   │   │   │   ├── contact_links.css
│   │   │   │   ├── dashboard.qss
│   │   │   │   ├── lang_scroll.qss
│   │   │   │   ├── scrollbar.qss
│   │   │   │   ├── settings.qss
│   │   │   │   ├── splash.qss
│   │   │   │   ├── templates.qss
│   │   │   │   ├── terms.qss
│   │   │   │   ├── terms_html.css
│   │   │   │   └── window_card.qss
│   │   │   └── light/
│   │   │       ├── style.qss
│   │   │       ├── advanced_conversions.qss
│   │   │       ├── advanced_group.qss
│   │   │       ├── contact_links.css
│   │   │       ├── dashboard.qss
│   │   │       ├── lang_scroll.qss
│   │   │       ├── scrollbar.qss
│   │   │       ├── settings.qss
│   │   │       ├── splash.qss
│   │   │       ├── templates.qss
│   │   │       ├── terms.qss
│   │   │       ├── terms_html.css
│   │   │       └── window_card.qss
│   │   └── custom_themes/              # Imported / bundled .fctheme themes (runtime-created)
│   │
│   ├── languages/
│   │   ├── blank.lang
│   │   ├── en-revisited.lang
│   │   ├── en.json
│   │   ├── fr.json
│   │   ├── it.lang
│   │   ├── ru.lang
│   │   ├── tr.lang
│   │   └── zh.lang
│   │
│   ├── legal/
│   │   ├── privacy_policy_{en,fr,it,ru,zh}.html
│   │   └── terms_conditions_{en,fr,it,ru,zh}.html
│   │
│   ├── LICENSE/
│   │   ├── LICENSE.txt
│   │   └── LICENSE_FR.txt
│   │
│   ├── fonts/
│   │
│   ├── icons/                          # 25 format/app icons (.ico, .png)
│   │
│   ├── Assets/                         # 68 achievement/rank/event images (.png, .svg) + app icons
│   │
│   └── SFX/                            # 25 sound effects (.ogg, .mp3)
├── packaging/                          # Build tooling & installer scripts
│   ├── dist/FCP/
│   │   └── FCP.exe                     # Bundled executable + _internal/
│   ├── build/                          # PyInstaller build intermediates
│   ├── build.spec                      # PyInstaller spec for main app
│   ├── quick_check.spec                # PyInstaller spec for quick check tool
│   ├── setup.iss                       # Inno Setup installer script
│   ├── build.ps1                       # Build main exe (personal — not committed)
│   ├── build_all.ps1                   # Build all targets
│   ├── build_installer.ps1             # Build installer via Inno Setup
│   ├── build_quick_check.ps1           # Build quick check exe
│   ├── manifest.xml                    # Windows app manifest
│   ├── version_info.txt                # Version resource info
│   └── installer_banner.png            # Installer banner image
│
├── tests/                              # Test suite (modules listed in the folder)
│
├── previews/                           # 16 screenshots/GIFs for README
│
├── Output/
│   └── FileConverterPro_Setup_v{version}.exe
│
├── pyproject.toml                      # Project metadata & dependencies
├── requirements.txt                    # Pinned dependencies
├── requirements-dev.txt                # Dev/Build dependencies (pytest, PyInstaller)
│
├── .gitignore
├── .gitattributes
├── README.md
├── ROADMAP.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
└── LICENSE.md
```
