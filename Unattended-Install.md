# Unattended install: database verification and demo data from the command line

For anything that installs or updates FreeITSM without a person at a browser - a hosting platform's one-click app, a Docker image, a test server rebuilt every night, a deploy pipeline. Two commands do what an administrator would otherwise click on **System → Database Verification** and **System → Demo Data**.

> **Version:** database verification from the command line has been there since 1.6.0. Importing demo data from the command line is new in **6.9.0**.

## The short version

```bash
cd /path/to/freeitsm
php scripts/db_verify_cli.php --apply --quiet && php scripts/demo_data_cli.php --all --apply
```

The first command creates and updates the database tables. The second imports every module's demo data, the bonus packs and the virtualisation demo - exactly what clicking every Import button on System → Demo Data would do. Both are safe to run on every deploy.

## Database verification: `scripts/db_verify_cli.php`

| Command | What it does |
|---|---|
| `php scripts/db_verify_cli.php` | **Preview** - reports what would change, changes nothing |
| `php scripts/db_verify_cli.php --apply` | Applies it: creates missing tables and columns, updates what changed |
| `... --apply --quiet` | The same, with no output - just the exit code (0 = success) |

It runs the same code as the **Database Verification** button and prints its result as JSON. ⚠️ Like the button, it can **alter and drop** columns that a release retired - take a backup first on an installation with real data.

## Demo data: `scripts/demo_data_cli.php` *(6.9.0)*

| Command | What it does |
|---|---|
| `php scripts/demo_data_cli.php` | Lists every demo module and how many demo rows it has now. Changes nothing. |
| `php scripts/demo_data_cli.php --all` | **Preview** - lists what `--all --apply` would import, in order. Changes nothing. |
| `php scripts/demo_data_cli.php --all --apply` | Imports every module **that is not there yet**: Core first, then each module, then the bonus packs (software installations, dashboards) and the virtualisation demo |
| `php scripts/demo_data_cli.php --module=tickets,assets --apply` | Imports (or replaces) just those modules, as the Import button does |
| add `--json` | A machine-readable summary on stdout |
| add `--quiet` | No output, just the exit code |
| `--help` | Usage and the list of module names |

**Exit codes:** `0` success (or nothing to do) · `1` an import failed (the message says which module and why; that module is rolled back, earlier ones stay) · `2` a mistake in the command (unknown module or option) · `3` the database is not ready - run database verification first.

### What a run looks like

```
$ php scripts/demo_data_cli.php --all --apply
  core               imported 141 rows
  tickets            imported 100 rows
  assets             imported 24 rows
  ...
  software-assets    imported 56 rows
  dashboards         imported 28 rows
  virtualisation     imported 94 rows

Done. Demo analysts sign in with the password demo1234 - fine for a demo site, never for a live one.
```

On a fresh install the whole set - 26 imports, about 2,700 rows - takes a couple of seconds.

### Running it again is safe

`--all` skips every module whose demo data is already there, so a deploy script can run it every time. It does not *replace* what is there, because it cannot do that safely in one go: Core's demo people are referenced by almost every other module's demo data, and the importer keeps database foreign keys switched on, so replacing Core while those rows exist is refused (with a message naming the modules in the way) rather than leaving broken references. To refresh one module, name it with `--module`.

### What it adds

The same data as the buttons on [Demo Data](Demo-Data) - including **four demo analysts whose password is `demo1234`**. That is what you want on a public demo site (visitors can sign in as different people), and exactly what you do not want on a live system. Every demo row is marked as demo data, and importing again only ever removes those rows, never real ones.

## Why this is safe on a server that is on the internet

The concern is a fair one: a script that changes the database must not be something a visitor can trigger from a browser. These scripts cannot be:

1. **They only run from a command line.** The first line of each script checks how it was started and refuses anything else with *403 Forbidden*. This works on every web server, whatever its configuration.
2. **The web server will not serve the folder.** `scripts/.htaccess` (Apache), `scripts/web.config` (IIS) and the shipped nginx configuration all deny every PHP file in `scripts/`.
3. **A test fails the build** if any script in that folder is ever missing the first-line check (`tests/web-exposure-guard.php`), and `tests/demo-data-cli.php` checks this script in particular.

To run them at all you need a shell account on the server - and anyone with that can already reach the database directly. The scripts give nobody anything they did not already have. That is also why there is **no token-protected web address** for these jobs: a secret URL is a door on the internet, and its secret ends up in deploy logs. A command on the server has no door.

## Recipes

**A hosted demo site, refreshed nightly** (cron, as the web server's user):

```bash
cd /var/www/freeitsm \
 && php scripts/db_verify_cli.php --apply --quiet \
 && php scripts/demo_data_cli.php --all --apply --quiet \
 || echo "FreeITSM demo refresh failed" | mail -s "FreeITSM" ops@example.com
```

**Docker:** run the same two commands with `docker exec <container> php ...` after the container starts.

**Checking from a script what is installed:**

```bash
php scripts/demo_data_cli.php --json
```

## Related

- [Installation](Installation)
- [Demo Data](Demo-Data) - the same thing from the browser
- [Demo Data - Developer Guide](Demo-Data-Developer-Guide) - how the importer works
- [Backup and restore](Backup-And-Restore) - `db_verify_cli.php` after restoring an older backup
- [Web exposure tests](Developer-Tests-Web-Exposure) - how the `scripts/` folder is kept off the web
