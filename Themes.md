# Themes

File Converter Pro ships with **Dark** and **Light** themes. The active theme follows your Windows setting by default; toggle it with **F2** or override it in **Settings → Themes**. Custom themes apply instantly across the app, including the Advanced Conversions dialog.

> ![Custom theme preview](https://raw.githubusercontent.com/Hyacinthe-primus/File_Converter_Pro/main/previews/preview_custom_theme.png)

---

## Install a theme

1. Download a `.fctheme` from the [FCP Themes gallery](https://github.com/Hyacinthe-primus/FCP-themes#themes).
2. In File Converter Pro, open **Settings → Themes** and click **Install a theme (.fctheme)**.
3. Pick the file, select the new theme in the list, then click **Apply** and **OK**.

To uninstall a custom theme, open **Settings → Themes**, find its card and click **Remove**. Built-in themes cannot be removed.

---

## Create or publish a theme

Theme-authoring documentation lives in one place so this page does not repeat it:

- **Create a theme**: start from the [theme template](https://github.com/Hyacinthe-primus/FCP-themes/tree/main/themes/theme_template) and follow [CONTRIBUTING.md](https://github.com/Hyacinthe-primus/FCP-themes/blob/main/CONTRIBUTING.md). It covers the folder layout, `metadata.ini`, required stylesheets, screenshots, packaging, testing and the pull-request workflow.
- **Publish or update a theme**: open a pull request against [FCP-themes](https://github.com/Hyacinthe-primus/FCP-themes) titled `[create-theme]: <name>` or `[update-theme]: <name>`. After merging, the repository workflow builds the `.fctheme` and refreshes the gallery automatically.
- **Report a theme problem**: use the [FCP-themes issue tracker](https://github.com/Hyacinthe-primus/FCP-themes/issues).

| I want to… | Where |
|---|---|
| Browse and download themes | [FCP Themes gallery](https://github.com/Hyacinthe-primus/FCP-themes#themes) |
| Install or remove a theme | **Settings → Themes** |
| Build a theme from scratch | [Template](https://github.com/Hyacinthe-primus/FCP-themes/tree/main/themes/theme_template) + [CONTRIBUTING.md](https://github.com/Hyacinthe-primus/FCP-themes/blob/main/CONTRIBUTING.md) |
| Submit or update a theme | [FCP-themes pull requests](https://github.com/Hyacinthe-primus/FCP-themes/pulls) |

---

## Theme storage

Installed and manually copied themes live in `styles/custom_themes/` next to `FCP.exe`; in the source tree the folder is `src/styles/custom_themes/`. Each theme has its own folder there. Themes copied by hand appear in the picker after restarting the app.
