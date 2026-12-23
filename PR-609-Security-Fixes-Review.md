# PR #609 - Security fixes - review

**PR:** [#609](https://github.com/edmozley/freeitsm/pull/609) by @cyber-nexus-75 · **Reviewed:** 23 December 2026 · **Verdict: Merge + fix** · Ships in the next release

## What the PR set out to do

A set of hardening fixes from a security audit:
- a logout page that crashed;
- lesson HTML shown unsanitised;
- files the web server should never hand out;
- the Docker image giving the web server write access to its own code;
- MySQL published on every network interface;
- a shell-injection pattern in a GitHub Actions workflow.

20 files, most of them configuration: `.gitignore`, `.dockerignore`, `.htaccess`, `web.config`, the Dockerfile, `docker-compose.yml` and the CI workflows.

## Verdict, and why

**Merge + fix.** Every problem the PR names is real, and most of its fixes are right. I confirmed the important ones on a test install before merging:
- `/logout.php` returned HTTP 500;
- `database/freeitsm.sql` downloaded with HTTP 200;
- a lesson containing `<img onerror>` ran its script in the course player.

But five of the changes would have broken working installs exactly as written, and a sixth left its own goal half done:
1. `.dockerignore` dropped `database/` from the image, which **Database Verification needs at run time**.
2. The Dockerfile's new write list missed three folders the app writes to.
3. `web.config` could take an IIS site down with a duplicate-entry error.
4. `.gitignore` would have hidden the `.env.example` the PR's own instructions tell people to copy.
5. On a host that allows rewrites but not access rules in `.htaccess`, the new root rule turned **every page into a 500**.
6. The Docker image's web root folder stayed writable by the web server, so new PHP files could still be dropped in. This was found only by building the image and trying.

The PR also says `.env.example` was created, but it is not in the PR. So I merged it, keeping the author's commit, and fixed those on top.

**The lesson for configuration PRs:** the PR states that no PHP was run and that everything was "verified by reading surrounding code". For `.gitignore`, `.dockerignore`, `web.config` and the Dockerfile, reading is not enough. Each one changes what a running install can do, and the breakage shows up only on that kind of install - Docker, IIS - where nobody develops. Run it, or prove it with a guard.

## What was good

- **Every finding was real**, and the PR first checked them against the latest code, dropping the ones already fixed. That is the right way to send an audit.
- **The workflow fix is the textbook one**: the tag reaches the shell through `env:`, as data, never pasted into the script.
- **`safeLessonHtml()` fails closed**: if the sanitiser has not loaded, the lesson shows as plain text instead of raw HTML.
- **The `get_email_detail.php` fix** found a genuine bug nobody had reported: a ticket opened by number never marked its first email as read.
- **Clear comments** saying why each change was made, in the house style.

## File by file

### `auth/logout.php` - accepted as is

**Problem:** the legacy `/logout.php` route (rewritten here by `.htaccess`) deleted a file named by `TOKEN_STORAGE_FILE`, a constant defined nowhere since file-based tokens were removed. On PHP 8 an undefined constant is a fatal error, so `/logout.php` answered **HTTP 500** instead of signing out.

```php
// Before
require_once __DIR__ . '/../config.php';

if (file_exists(TOKEN_STORAGE_FILE)) {
    unlink(TOKEN_STORAGE_FILE);
}

echo json_encode(['success' => true]);
```

```php
// After
require_once __DIR__ . '/../config.php';

header('Location: ' . (defined('BASE_URL') ? BASE_URL : '/') . 'auth/analyst_logout.php');
exit;
```

**Checked:** `BASE_URL` is always defined (`config.php` loads `includes/base_url.php`), so the redirect is right on a domain root and in a subfolder alike. On the test install `/logout.php` went from **500** to **302 -> auth/analyst_logout.php**.

### `api/tickets/get_email_detail.php` - accepted as is

**Problem:** the endpoint can be called with an email `id` or with a `ticket_id`. With `ticket_id`, `$emailId` is null, so marking the email read ran `UPDATE emails SET is_read = 1 WHERE id = NULL` - which updates nothing.

```php
// Before
if (!$email['is_read']) {
    ...
    $updateStmt->execute([$emailId]);
}
```

```php
// After
if (!$email['is_read'] && !empty($email['id'])) {
    ...
    $updateStmt->execute([(int)$email['id']]);
}
```

**Checked:** `e.id` is in the query, and the `!empty()` guard covers a ticket with no email (its `LEFT JOIN` gives a null id).

### `assets/js/lms-native-player.js`, `lms/native-player.php`, `self-service/course.php` - accepted as is

**Problem:** an authored lesson's body was inserted into the page **raw**. Lesson HTML is not cleaned when it is saved either. So anything stored in a lesson - by an author, or by the LMS's AI authoring - ran in the browser of every analyst and portal user who opened the course. Neither page loaded `safe-html.js`.

```javascript
// Before
let html = `<article class="lms-lesson-body"><h1>${esc(l.title)}</h1>${l.body || ''}</article>`;
```

```javascript
// After
const safeLessonHtml = (html) => {
    if (!html) return '';
    if (typeof safeHtmlFragment !== 'function') {
        console.error('FreeITSM: assets/js/safe-html.js did not load — lesson shown as plain text.');
        return esc(html);
    }
    return safeHtmlFragment(html);
};
...
let html = `<article class="lms-lesson-body"><h1>${esc(l.title)}</h1>${safeLessonHtml(l.body || '')}</article>`;
```

```html
<!-- After, in both pages, before the player -->
<script src="../assets/js/safe-html.js?v=5"></script>
<script src="../assets/js/lms-native-player.js?v=5"></script>
```

**Checked:**
- In the real player, a lesson holding `<img onerror>`, `<script>` and a `javascript:` link:
  - **before**, the script ran (`fired: 1`);
  - **after**, all three are stripped and nothing runs, while bold, italic, a list and a normal link survive.
- The lesson editor has no Media button, so there are no embedded videos for the sanitiser's `allowEmbeds` option to keep - the plain call is right.

### `assets/js/calendar.js` - accepted, plus a cache-buster

**Problem:** the ticket pop-up on Tickets -> Calendar wrote the status and priority names unescaped.

```javascript
// Before
<div class="ticket-detail-value">${ticket.status}</div>
<div class="ticket-detail-value">${ticket.priority}</div>
```

```javascript
// After
<div class="ticket-detail-value">${escapeHtml(ticket.status || '')}</div>
<div class="ticket-detail-value">${escapeHtml(ticket.priority || '')}</div>
```

**Checked:** the endpoint returns plain names (`ts.name`, `tp.name`), so nothing on screen changes.

**Added on top:** the PR did not bump the script's cache-buster, so browsers would have kept the old file. `tickets/calendar.php` now loads `calendar.js?v=13`.

### `.htaccess` - accepted, rule rewritten

**Problem:** on Apache - and so in the official Docker image - files that should never be served were downloadable. On the test install `database/freeitsm.sql` answered **200**. The schema is public on GitHub anyway; the real danger is a stray `config.php.bak`, `.swp` or `.orig` copy, which hands out the database password as plain text.

```apache
# PR
<IfModule mod_authz_core.c>
    <FilesMatch "\.(sql|bak|orig|swp|dist|sample|log|ini|ldif|mso)$">
        Require all denied
    </FilesMatch>
</IfModule>
<IfModule !mod_authz_core.c>
    <FilesMatch "\.(sql|bak|orig|swp|dist|sample|log|ini|ldif|mso)$">
        Order allow,deny
        Deny from all
    </FilesMatch>
</IfModule>
```

**What had to change:** this was the first `Require` / `Order` directive in the **root** `.htaccess`. `Require` is only allowed in `.htaccess` where the server's `AllowOverride` includes `AuthConfig`. Some hosts allow rewrites in `.htaccess` but not access rules, and there Apache refuses the directive - and the whole site answers **500**, not just these files. The rule is now a redirect, which needs only the permission the file's rewrites already need:

```apache
# After
<IfModule mod_alias.c>
    RedirectMatch 404 "(?i)\.(sql|bak|orig|swp|dist|sample|log|ini|ldif|mso)$"
</IfModule>
```

It is `RedirectMatch` (mod_alias) rather than a `RewriteRule` for a second reason: a folder with its own rewrite rules (`auth/`, `api/v1/`) does not inherit the root file's rewrites, but it does inherit this.

**Proved in the `php:8.4-apache` image**, the same file under two server settings:

| The server allows in `.htaccess` | The PR's rule | The rule now |
|---|---|---|
| everything except access rules (no `AuthConfig` / `Limit`) | **every page 500** - *"Require not allowed in &lt;FilesMatch&gt; context"* | pages 200, `x.bak` 404 |
| everything (`AllowOverride All`) | pages 200, `x.bak` 403 | pages 200, `x.bak` 404 |

**Checked:**
- Ticket attachments are **not** affected - someone attaching a `.log` file can still download it. Every upload folder already denies the web, and files are served by PHP reading them from disk.
- No file the app serves on purpose has these extensions (`db_config.sample.php` ends in `.php`).
- The guards `htaccess-php-guard` (64) and `web-exposure-guard` (35) pass.
- On the test install a stray `.bak` (root) and a `.log` (inside `api/v1/`, which has its own rewrites) answer **404**, the schema **403** (`database/.htaccess`); normal pages, the API, logout and the portal still load.

### `web.config` - accepted, made safe

**Problem:** IIS had no equivalent of the rule above.

**What had to change:** the PR added each extension with a bare `<add>`. IIS refuses a duplicate collection entry. On a server whose own configuration already denies one of these extensions, every request to the app would fail with **HTTP 500.19** - the whole site down, not just one file. Each `<add>` now has a `<remove>` first, which is harmless when there is nothing to remove.

```xml
<!-- PR -->
<fileExtensions>
    <add fileExtension=".sql" allowed="false" />
    <add fileExtension=".bak" allowed="false" />
    ...
```

```xml
<!-- After -->
<fileExtensions>
    <remove fileExtension=".sql" />
    <add fileExtension=".sql" allowed="false" />
    <remove fileExtension=".bak" />
    <add fileExtension=".bak" allowed="false" />
    ...
```

**Checked:**
- `requestFiltering` is unlocked on a default IIS - the folder `web.config` files already use it.
- Both files parse as XML.

### `database/.htaccess`, `database/web.config` - added by me

**Problem:** the PR's nginx rule blocks the whole `database/` folder, but on Apache and IIS only `.sql` was covered, so the demo dataset (`demo-data/*.json`) stayed downloadable.

**Fix:** the same deny-all pair the `logs/` folder uses.
- Nothing fetches this folder over the web: PHP reads it from disk.
- On the test install `database/demo-data/core.json` went from **200** to **403**, and **System -> Demo Data** still imports (`demo-data-cli`, 12 of 12).

### `deploy/nginx/freeitsm.conf` - accepted as is

```nginx
# After (added)
location ^~ /database/                       { return 404; }
```

### `.dockerignore` - one line taken out

**Problem the PR fixed:** `COPY . /var/www/html/` copies everything not excluded into the image's web root. Excluding `deploy/`, `samples/`, `.github/` and `.env` is right.

**What had to change:** it also excluded `database/`, with the reasoning that docker-compose mounts the schema into the database container. But the **app** reads `database/` at run time:
- Database Verification parses `database/freeitsm.sql` to know what every table should look like (`includes/db_verify_column_parse.php`, `db_verify_index_parse.php`);
- deleting a record reads its foreign keys from it (`includes/record_delete.php`);
- System -> Demo Data imports `database/demo-data/`.

Without the folder, Database Verification would break on every Docker install.

```text
# PR
database/
```

```text
# After
# TRAP: database/ is NOT listed here, and must not be. The app reads it at run
# time inside the image: Database Verification parses database/freeitsm.sql
# (includes/db_verify_column_parse.php, db_verify_index_parse.php), deleting a
# record reads its foreign keys from it (includes/record_delete.php), and
# System -> Demo Data imports database/demo-data/. It is kept off the WEB by
# database/.htaccess and database/web.config instead (PR #609 review).
```

### `Dockerfile` - accepted, list completed

**Problem:** the image ran `chown -R www-data:www-data /var/www/html`, making every PHP file writable by the web server. A file-write bug anywhere could then rewrite the application itself. The PR hands www-data only the folders the app writes to, and leaves the code to root. That is the right design.

**What had to change:** the list covered every upload store but missed three folders the app also writes to at run time. Each would have stopped working in Docker only:
- `logs/` - background job output and the Intune sync logs (`includes/app_logs.php`), which would have stopped silently;
- `local/` - an administrator's own Feature Bingo cards;
- `engineering-wiki/code/` - the code map the scanner writes from the screen.

They were found by listing what a long-running install has actually written (`git status --ignored`), not by reading code.

```dockerfile
# Before (main)
    && chown -R www-data:www-data /var/www/html /var/www/encryption_keys /var/www/tls \
```

```dockerfile
# After (PR + these three)
    && chown -R www-data:www-data \
       /var/www/html/tickets/attachments \
       /var/www/html/change-management/attachments \
       /var/www/html/uploads \
       ...
       /var/www/html/forms/images \
       /var/www/html/logs \
       /var/www/html/local \
       /var/www/html/engineering-wiki/code \
       /var/www/encryption_keys \
       /var/www/tls \
```

**So it cannot drift again:** a new guard, `tests/docker-writable-dirs.php`, now runs in CI. It reads the Dockerfile and fails if any file store, any persistent folder or one of these three is not writable - or if the whole web root is handed back to www-data. Against the PR's Dockerfile it fails on exactly these three; against the merged one, 37 of 37 pass.

**A gap the PR left open, found by building the image:** the PR made the code files root's, but not the web root **folder** itself. The official `php:apache` base image creates `/var/www/html` as www-data's, and `COPY` keeps the folder's owner. In the built image, as www-data, it was still possible to create `zz-new.php` in the web root and to rename `index.php` away - most of what the change set out to stop. One line closes it:

```dockerfile
# After (added)
    && chown root:root /var/www/html \
    && chown -R www-data:www-data \
```

The guard checks for that line too.

**Proved in the built image**, then the whole stack run with `docker compose`:
- **www-data cannot change code:**
  - every code file and folder is root's;
  - www-data cannot create a file in the web root, rename `index.php` or append to `includes/functions.php`.
- **www-data can still write where the app needs it:** all 16 storage folders, including the three added.
- **The rest of the app still works:**
  - `database/` is in the image, and Database Verification ran with 0 errors;
  - a background job pass wrote its logs to `logs/jobs/` as www-data;
  - `database/freeitsm.sql` answers **403** over the web;
  - the app connected to MySQL with a **non-default password** passed through the environment;
  - MySQL's port listened on `127.0.0.1` only.

### `docker-compose.yml` - accepted, port kept on localhost

**Problem:** MySQL was published on **every** network interface (`"3307:3306"`) with the default passwords from this file, so anyone who could reach the machine could try them. The passwords themselves were written into the tracked file.

The PR's password change is right: they come from `.env`, falling back to the old defaults so nothing changes for an install without one.

```yaml
# Before
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_PASSWORD: freeitsm
    ports:
      - "3307:3306"
```

**What had to change:** the PR removed the port entirely. That would quietly break anything on the host that uses it - a backup script, a database client. The port is now kept, bound to this computer only, which closes the network exposure and breaks nothing:

```yaml
# After
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-rootpassword}
      MYSQL_PASSWORD: ${DB_PASSWORD:-freeitsm}
    ports:
      - "127.0.0.1:3307:3306"
```

**Added:** a TRAP comment the PR did not mention. MySQL reads these passwords **only when it first creates the database volume**. Changing them in `.env` on a running install leaves MySQL on the old password while the app uses the new one, and FreeITSM cannot connect. Change it inside MySQL first (`ALTER USER`), then in `.env`.

### `.env.example` - added by me

The PR's description says it created this file, but it was not in the PR, while `docker-compose.yml` tells people to copy it. It lists `DB_NAME`, `DB_USER`, `DB_PASSWORD` and `MYSQL_ROOT_PASSWORD` with the old defaults, and the same warning about running installs.

### `.gitignore` - accepted, two corrections

**Problem the PR fixed:** a real `db_config.php`, private keys and certificates, and `.env` variants could be committed by mistake.

**What had to change:**
- `db_config.php` unanchored also matched **`docker/db_config.php`** - a tracked file the Docker image needs. Git keeps tracking it, but a fresh copy or a rename would vanish from commits without a word. It is now `/db_config.php` (the root only - where a real one could appear).
- `.env.*` also matched **`.env.example`**, the template people are told to copy. An exception keeps it.

```gitignore
# PR
db_config.php
...
.env.*
```

```gitignore
# After
/db_config.php
...
.env.*
# ...except the template docker-compose.yml tells people to copy. It holds no secrets.
!.env.example
```

**Checked with `git check-ignore`:**
- `db_config.php` (root), `.env.prod` and a stray `x.pem` are ignored;
- `docker/db_config.php`, `.env.example`, `includes/cacert.pem` and the new `database/.htaccess` are not.

### `.github/workflows/docker-publish.yml` - accepted as is

**Problem:** the release tag was pasted straight into a shell script (`TAG="${{ ... }}"`). A tag crafted with shell syntax would run as code on the build runner (CWE-78). Only someone with write access can push a tag or run the workflow, so this was not open to outsiders - but it is the pattern GitHub warns about.

```yaml
# Before
      - name: Version constant must match the tag
        run: |
          TAG="${{ github.event.inputs.tag || github.ref_name }}"
```

```yaml
# After
      - name: Version constant must match the tag
        env:
          TAG: ${{ github.event.inputs.tag || github.ref_name }}
        run: |
          EXPECTED="${TAG#v}"
```

The same for the published tags in the summary step, plus a 60-minute timeout (recent publishes took 16-22 minutes) and one publish per tag at a time.

### `.github/workflows/i18n-drift.yml`, `page-health.yml`, `php-floor.yml`, `schema-drift.yml`, `web-exposure.yml` - accepted, one change

The PR adds a read-only token (`permissions: contents: read`), a timeout and concurrency to each.

**Checked:**
- none of the five writes anything (no comments, no artifacts, no `gh`);
- the longest of their last 15 runs took 90 seconds, well inside the 5-10 minute timeouts.

**What had to change:** `cancel-in-progress: true` also cancelled runs on **main**. Two pushes in quick succession would leave the first commit with no complete check, and every push to main is checked. Stale runs are now cancelled on pull requests only:

```yaml
# PR
  cancel-in-progress: true
```

```yaml
# After
# TRAP: never on main - every commit pushed to main gets its own complete run, so a
# failure is always pinned to the commit that caused it (PR #609 review).
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
```

`web-exposure.yml` also runs the new `docker-writable-dirs.php` guard.

### `scripts/sync_updates_website.php` - accepted as is

Titles sent to the website's archived Updates feed now have HTML entities decoded (`&mdash;` -> a real dash) before the Markdown is stripped. The titles come from the changelog, so there is no untrusted input.

## Tests

| Test | Result |
|---|---|
| `/logout.php` on the test install | 500 -> **302** to `auth/analyst_logout.php` |
| `database/freeitsm.sql`, `database/demo-data/core.json`, a stray `.bak` and `.log` | 200 -> **403**; normal pages 200 |
| A hostile lesson in the real course player (Chrome) | before: the script ran; after: stripped, formatting kept |
| `tests/docker-writable-dirs.php` (new, in CI) | 38 / 38; the PR's Dockerfile fails it on 3 folders and the web root |
| The image, built and run with `docker compose` | code not writable by www-data, web root folder root's; 16 storage folders writable; Database Verification 0 errors; job logs written; schema 403; non-default DB password works; MySQL on 127.0.0.1 only |
| `demo-data-cli` / Database Verification | 12 / 12; verification clean |
| `htaccess-php-guard`, `web-exposure-guard` | 64 / 64, 35 / 35 |
| `git check-ignore` on each new pattern | as listed above |

## Files

| File | |
|---|---|
| 🔴 `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `.gitignore`, `web.config` | PR + my fixes |
| 🔴 `.htaccess` | PR's rule replaced by a redirect (whole-site 500 risk) |
| 🟡 `deploy/nginx/freeitsm.conf`, `auth/logout.php`, `api/tickets/get_email_detail.php`, `assets/js/lms-native-player.js`, `lms/native-player.php`, `self-service/course.php`, `scripts/sync_updates_website.php`, `.github/workflows/docker-publish.yml` | PR as is |
| 🟡 `assets/js/calendar.js` + `tickets/calendar.php` | PR + cache-buster |
| 🟡 the five check workflows | PR + cancel on pull requests only |
| 🟢 `database/.htaccess`, `database/web.config`, `.env.example`, `tests/docker-writable-dirs.php` | new |

## What this means for you

- **Apache and IIS:** backup, dump and log files in the web folder, and the `database/` folder, are no longer downloadable. Nothing you use stops working.
- **Docker:** the web server can no longer change FreeITSM's own code - only the folders it stores things in. MySQL's port 3307 now answers only on the Docker host itself. To set your own database passwords, copy `.env.example` to `.env` **before the first start**, or change them inside MySQL first on a running install.
- **Courses:** lessons show their formatting as before. Anything in a lesson that could run a script is removed when it is shown.
- `/logout.php` signs you out instead of showing an error.
