# Translations - filling a language's gaps yourself

*(After 5.19.0, [#329](https://github.com/edmozley/freeitsm/issues/329), from @pappas81's idea in #303.)* **System → Translations**, administrators only.

FreeITSM ships in many languages, and each one falls a little behind English as new screens are added - a string nobody has translated yet shows in English. This page lets you fill those gaps yourself: **no programming, no access to the server**, and nothing in the application is changed.

![System -> Translations: how complete Dutch is, Download and Upload, and the parts with strings missing](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/enhancements/329-translations.png)

## How complete is a language?

Choose the **Language**. The line and the bar show how much is translated - what came with FreeITSM (grey) and what was uploaded here (green) - and how many strings still show in English. The table lists each part of FreeITSM with strings missing or uploaded.

## Download, translate, upload

1. **Download** - a zip with one `.tsv` file per part of FreeITSM: each line is a key, a tab, then the English. A `README.txt` lists the rules and the words the language already uses, so new strings match the rest of the screens.
2. **Translate** the text after each tab - by hand, or give a file and the README's rules to an AI tool. Keep the key, the tab, every `{placeholder}`, HTML tags such as `<strong>`, and `\n` line breaks.
3. **Upload** the files, or the zip, on the same page. Every line is checked exactly as the project checks its own translations:
   - a line that passes is **used straight away**;
   - a line that does not - a lost `{placeholder}`, a missing tag, a key that does not exist - is **listed with the reason**, and the rest of the file is still used;
   - a line left in English is simply not stored.

## Export and Remove

- **Export** gives back everything uploaded for the language, in the exact form the project merges. Offer it at [github.com/edmozley/freeitsm](https://github.com/edmozley/freeitsm) and everyone gets it in the next release.
- **Remove** takes uploaded strings away - for the whole language, or one part from its row. Those screens go back to the shipped translation, or English.

## Good to know

- **Nothing in the application changes.** Uploads are kept in the database and survive an upgrade; they also work on Docker and read-only installs.
- **An uploaded string wins.** If a later release translates the same string, yours is still shown until you remove it.
- **No cost per page.** Pages never ask the database for translations: each upload writes a small cache file the pages read like a language file.
- **English cannot be changed** here - it is the source every language is checked against.
- Every upload and removal is in the system log.

## Related

- How it works: [Translations - Developer Guide](Translations-Upload-Developer-Guide)
- Design and decisions: [Translations-Upload-Design](Translations-Upload-Design)
- [Internationalisation](Internationalisation) · In-app help: **System → Help → Translations**
