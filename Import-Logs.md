# Import logs

**Reporting → Logs → Imports** - every spreadsheet imported into **System → Cost centres** or **System → Accounts**, step by step, while detailed import logging is on. *(Added after 6.7.0, [#557](https://github.com/edmozley/freeitsm/issues/557).)*

![The Imports card on Reporting → Logs](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/import-logs-card.png)

## Why it exists

When an import says no, the screen lists the rows it refused. What it can't tell you is *which file actually arrived* - the question behind "I fixed the file but it still used the old one" ([#557](Issue-557-Import-Kept-The-Old-File)). The import log answers it, and everything around it.

## Switching it on

**Reporting → Settings → Imports → Log every import in detail**, and **Save**. Set how many days runs are kept beside it (30 unless changed).

![The switch on Reporting → Settings](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/import-logs-settings.png)

- **Off by default.** While it's off nothing is logged.
- **Administrators only** - both the switch and the log, because the rows can hold email addresses (an owner, a deputy). The imports themselves are administrators only too.

## Reading it

Each **Preview** and each **Import** is one run: when, who, which company, the file, how many rows, and the outcome - **OK**, **Refused** (some rows were refused, so nothing was written) or **Failed** (the file could not be used at all).

![The list of runs](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/import-logs-list.png)

Click a run to see every step:

| Step | What it records |
|---|---|
| **File** | the name, the type the browser said, the size, and when the file was last saved on the computer it came from |
| **Server** | where PHP stored it while it was read (the temporary path and the upload folder), that it was a real upload, its size on disk and its **SHA-256 fingerprint** |
| **Workbook** | how many rows were read; for an .xlsx, the sheets, which one was read, and when and by whom Excel last saved it; that it was read in memory and no copy was written |
| **Columns** | every heading, in its spreadsheet column, and what it was recognised as - or *ignored*; the columns the import knows that the file doesn't have (those are left as they are) |
| **Row** | one line per row: **Skipped** (empty), **Create**, **Update** (and which fields), **Unchanged**, **Refused** (and why), or **Inactive** (not in the file, with *Make missing ones inactive* ticked) - each with the values that were read |
| **End** | that the temporary file was deleted and is gone, that nothing is kept on the server between Preview and Import, and the outcome |

![One run](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/import-logs-run.png)
![The end of a run: the rows, and the temporary file deleted](https://raw.githubusercontent.com/wiki/edmozley/freeitsm/images/import-logs-run-end.png)

The buttons above the lines narrow them down: **Problems**, **Changes**, **Rows**, or **File and server**.

## "It still used my old file"

Compare the **fingerprints** (SHA-256) of the two runs:

- **The same fingerprint** - the same bytes arrived both times, whatever the file was called. The browser sent the old file: choose the fixed one again.
- **A different fingerprint** - the server read the new file. Its **Row** lines say exactly what it found in it, and **Refused** says why each row was turned down - often a different row from the one you fixed, or an owner who is deactivated or belongs to another company.

## Decided

| Date | Decision | Why |
|---|---|---|
| 17 Dec 2026 | A setting, off by default (Ed) | a verbose log stores the values from people's files |
| 17 Dec 2026 | Administrators only | the imports are administrators only, and rows hold email addresses |
| 17 Dec 2026 | Record the file's journey on the server, and delete the temporary file explicitly (Ed: "where on the server the file goes ... and is it being flushed out at the end") | deleting it ourselves is what lets the log prove it's gone |
| 17 Dec 2026 | Kept 30 days, changeable | long enough to look into a problem; not a permanent copy of people's data |

Related: [Cost centres](Cost-Centres) · [Chart of accounts](Chart-of-Accounts) · [Background jobs](Background-Jobs) · [Import logs - Developer Guide](Import-Logs-Developer-Guide)
