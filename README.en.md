# Burp Japanese Translator

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![Java](https://img.shields.io/badge/Java-17+-orange.svg) ![Release](https://img.shields.io/github/v/release/ana464646/burpsuite_japanese)

**Languages:** [日本語](README.md) | English

A Burp Suite extension that makes Scanner Issues readable in Japanese.

## Features

- Adds a Suite tab **`日本語（診断結果）`** that lists the Issues in the Site map
  - Selecting an Issue shows the original text and its Japanese translation (translated with a slight delay)
- Issue table can be sorted by severity, confidence, etc., and shows both EN / JP names
- Right-click a selected Issue → **show it in Japanese** (dialog)
- "Report all Issues in Japanese" button, for pasting into a report

## Requirements

- JDK 17 or later
- Burp Suite (Montoya API)
- Internet connection (uses `translate.googleapis.com`)

## Build

```powershell
$env:JAVA_HOME = "C:\path\to\jdk"   # example
.\gradlew.bat shadowJar
```

Output: `build\libs\BurpJapaneseTranslator-1.0-SNAPSHOT.jar`

## Install into Burp

1. Burp Suite → **Extensions** → **Add**
2. Extension type: `Java`
3. Select the built JAR as the extension file

## How translation works

- Each text (name, detail, background, remediation) is flattened to plain text (HTML-like tags are stripped/converted), then translated.
- Uses Google Translate's unofficial endpoint (`sl=auto` → `tl=ja`).
- Translations are kept in memory only and never written to disk.

## Notes

- The free endpoint may be rate-limited or blocked in some environments.
- Machine translation is not perfect; read the original text for important decisions.

## License

MIT
