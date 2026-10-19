# Internationalization

File Converter Pro ships with **French** and **English** as built-in translations (`languages/fr.json`, `languages/en.json`). Six more files are bundled in the `languages/` folder and auto-loaded on startup:

| File | Language |
|------|----------|
| `zh.lang` | 🇨🇳 简体中文 (Chinese) |
| `ru.lang` | 🇷🇺 Русский (Russian) |
| `it.lang` | 🇮🇹 Italiano (Italian) |
| `tr.lang` | 🇹🇷 Türkçe (Turkish) |
| `en-revisited.lang` | 🇬🇧 English (Revisited) |
| `blank.lang` | "My Language" (empty template for translators) |

Anyone can add a new language without touching the source code:

1. Create a `.lang` file (UTF-8 JSON) using an existing language file as reference.
2. Place it in the `languages/` folder in the internal folder next to the executable (or in the source tree).
3. The new language is detected and listed in **Settings** automatically on next launch.
4. When translating, keep **every key** that exists in `fr.json` (the source language): a structural test (`tests/test_architecture.py`) fails the test suite if any language file is missing keys, and all strings used in the code as named keys must exist in `fr.json`.

See [CONTRIBUTING.md](https://github.com/Hyacinthe-primus/File_Converter_Pro/blob/main/CONTRIBUTING.md) for a step-by-step guide.