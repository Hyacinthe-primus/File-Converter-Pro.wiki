# Themes

File Converter Pro ships with two built-in themes, **Dark** and **Light**. The active theme follows your Windows setting by default (toggle it anytime with **F2**, or override it in **Settings → Themes**).

The application does not bundle extra themes, but you can install community themes or create your own. A theme is just a folder of stylesheets, so anyone can build one without compiling anything. Ready-made themes, a complete starter template and contribution guidelines live in the [FCP Themes repository](https://github.com/Hyacinthe-primus/FCP-themes).

---

## How themes work

**Built-in themes** live in `styles/themes/`:

```
styles/
└── themes/
    ├── dark/                       # Built-in dark theme
    ├── light/                      # Built-in light theme
    ├── buttons.qss                 # Shared, applies to every theme
    ├── window_card.qss
    ├── history_calendar.qss
    └── history_date.qss
```

The `.qss` files that sit directly inside `styles/themes/` are theme-independent: they apply everywhere and should normally be left alone.

**Custom themes** live in their own folder under `styles/custom_themes/`:

```
styles/
└── custom_themes/
    └── Ocean/                     # Your custom theme
        ├── metadata.ini           # Name, author, kind, optional preview
        ├── preview.png            # Optional thumbnail shown in the picker
        ├── style.qss              # Main stylesheet
        ├── advanced_conversions.qss
        ├── advanced_group.qss
        ├── contact_links.css
        ├── dashboard.qss
        ├── lang_scroll.qss
        ├── scrollbar.qss
        ├── settings.qss
        ├── templates.qss
        ├── terms.qss
        ├── terms_html.css
        ├── splash.qss             # Optional - splash screen
        └── window_card.qss        # Optional - Quick Convert window
```

Every custom theme must contain the eleven required stylesheets above. A `metadata.ini` is strongly recommended so the theme picker shows a proper name, author and dark/light kind. Custom themes automatically apply to the Advanced Conversions dialog; no restart is needed. `splash.qss` and `window_card.qss` are optional: when missing, the app uses the dark/light version matching the theme's `kind`.

---

## Community themes

Browse and download ready-made themes from the [FCP Themes repository](https://github.com/Hyacinthe-primus/FCP-themes). Every `.fctheme` file there installs through **Settings → Themes → Install a theme (.fctheme)**.

Use that repository's issue tracker for theme requests or problems with a published theme.

---

## Create your own theme

The [FCP Themes repository](https://github.com/Hyacinthe-primus/FCP-themes) has a complete starter template and full step-by-step instructions in its [CONTRIBUTING.md](https://github.com/Hyacinthe-primus/FCP-themes/blob/main/CONTRIBUTING.md). Start there instead of copying files from the app.

---

## metadata.ini

A small INI file that describes your theme:

```ini
[theme]
name = Ocean
author = You
version = 1.0
description = A calm blue dark theme
kind = dark
preview = preview.png
```

| Field | Meaning |
|-------|---------|
| `name` | Display name shown in the theme picker |
| `author` | Who made the theme |
| `version` | Theme version |
| `description` | Short description shown in the picker |
| `kind` | `dark` or `light`, used for system behavior (tray icon, window chrome) |
| `preview` | Optional image file inside the theme folder, shown as thumbnail |

---

## Theme files reference

| File | What it styles |
|------|----------------|
| `style.qss` | Main window, buttons, inputs, group boxes, menus, dialogs, tooltips |
| `advanced_conversions.qss` | Advanced conversions panel |
| `advanced_group.qss` | Grouped option cards |
| `contact_links.css` | Contact and about links (HTML) |
| `dashboard.qss` | Statistics dashboard |
| `lang_scroll.qss` | Language picker scroll area |
| `scrollbar.qss` | Scrollbar appearance |
| `settings.qss` | Settings dialog (language/theme lists, buttons, hints) |
| `templates.qss` | Template Manager |
| `terms.qss` | Terms of Use and Privacy dialogs |
| `terms_html.css` | HTML content inside Terms/Privacy dialogs |
| `splash.qss` *(optional)* | Startup splash screen |
| `window_card.qss` *(optional)* | Quick Convert window from the Windows context menu |

---

## Importing a theme

There are two ways to add a custom theme.

**Manual copy.** Paste the theme folder into `styles/custom_themes/` and relaunch the app. No zipping needed.

**.fctheme import.** A `.fctheme` file is simply a ZIP archive containing the theme. To create one:

1. Select the theme folder (the one with `metadata.ini` inside).
2. Compress it into a `.zip` archive.
3. Rename the archive to `.fctheme` (e.g. `Ocean.fctheme`).

Then import it from **Settings → Themes → Import**, pick the `.fctheme` file, and the theme is installed automatically.

> The archive must contain `metadata.ini` and all eleven required stylesheets. If a file is missing, the import is rejected and the app tells you which one.

---

## Sharing a theme

Share the `.fctheme` file with a friend. They import it from **Settings → Themes → Install a theme (.fctheme)** and it appears in their theme picker, no installation steps needed.

To publish a theme for everyone, submit it to the [FCP Themes repository](https://github.com/Hyacinthe-primus/FCP-themes) following its [CONTRIBUTING.md](https://github.com/Hyacinthe-primus/FCP-themes/blob/main/CONTRIBUTING.md). Once merged, the repository builds the `.fctheme` and adds it to the gallery.

---

## Colors

Theme colors are plain hex values in Qt QSS format:

```css
QMainWindow, QWidget {
    background-color: #0d1117;   /* background */
    color: #e6edf3;              /* default text */
}
QPushButton {
    background-color: #21262d;   /* button background */
    color: #c9d1d9;              /* button text */
    border: 1px solid #30363d;
}
```

- `#rrggbb` is a fully opaque color.
- `#rrggbbaa` adds an alpha channel (the last two digits, 00 to ff, control transparency).
- QSS supports `:hover`, `:pressed`, `:disabled`, and `:checked` pseudo-states for interactive feedback, exactly like the built-in themes use them.

---

## Screenshot

> ![Custom_theme_preview](https://raw.githubusercontent.com/Hyacinthe-primus/File_Converter_Pro/main/previews/preview_custom_theme.png)

---

## Tips

- **Know your CSS first**: themes are written in Qt QSS, a CSS-like language. Basic CSS knowledge (or experience with Qt style sheets) is required to understand what each rule does, so you do not mess up the shared files. Start small: change one color at a time instead of editing everything at once.
- **Keep a backup**: copy `themes/theme_template` from the FCP Themes repository (or the built-in `dark`/`light` folder) elsewhere before editing, so you can always start fresh.
- **One change at a time**: edit a single color, relaunch, and check. It is much easier to debug than rewriting everything at once.
- **Test both lists**: dashboard and templates have their own files; do not forget to check them if your theme looks fine in the main window but off in those panels.
