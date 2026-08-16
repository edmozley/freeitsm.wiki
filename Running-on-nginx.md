# Running on nginx

FreeITSM runs on nginx, but **nginx needs a configuration file that Apache does not**, and that file is not optional. Without it your ticket attachments are downloadable by anyone who knows the URL.

The config ships in the repository at **`deploy/nginx/freeitsm.conf`**.

Related: [Root folder tidy](Root-Folder-Tidy) · [issue #68](https://github.com/edmozley/freeitsm/issues/68)

---

## Why nginx needs anything at all

Apache reads `.htaccess` files scattered through the application and applies whatever it finds. **nginx has no equivalent and never reads them.** Neither does Apache itself when a site is configured with `AllowOverride None`.

FreeITSM ships twelve `.htaccess` files. Three are conveniences. **Nine are security controls.**

That distinction is the whole of this page. If the pretty URLs were all that was at stake, running without them would just be untidy. What is actually at stake is this, measured on a real nginx serving a real FreeITSM:

| Request | Plain nginx | With `deploy/nginx/freeitsm.conf` |
|---|---|---|
| `/tickets/attachments/0/514/<file>.pdf` | **200 — 404,048 bytes served** | 404 |
| `/.git/config` | **200 — repository config served** | 404 |
| `/recordings/`, `/war-room/attachments/` | served | 404 |

Every one of those attachment files is meant to be reached through a PHP endpoint that checks who you are and whether the ticket is yours. Served straight off disk, none of those checks happen.

---

## Install

1. **Copy the config**

   ```bash
   sudo cp deploy/nginx/freeitsm.conf /etc/nginx/sites-available/freeitsm.conf
   sudo ln -s /etc/nginx/sites-available/freeitsm.conf /etc/nginx/sites-enabled/
   ```

2. **Edit the three marked lines** — each is commented `# <-- CHANGE ME`:

   | Setting | What to put |
   |---|---|
   | `server_name` | your hostname, e.g. `itsm.example.com` |
   | `root` | the folder containing `index.php` |
   | `fastcgi_pass` | your PHP-FPM socket or address |

3. **Test and reload**

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

4. **Verify the protection is actually on.** Do not skip this — it is two commands and it is the difference between a private service desk and a public one. Upload a file to any ticket, then request it directly:

   ```bash
   curl -o /dev/null -w '%{http_code}\n' https://itsm.example.com/tickets/attachments/
   curl -o /dev/null -w '%{http_code}\n' https://itsm.example.com/.git/config
   ```

   **Both must print `404`.** A `200` or a `403` listing means the config is not being applied — check it is symlinked into `sites-enabled` and that no earlier `server` block is matching first.

---

## What the config does

### Security (do not remove)

| Section | Replaces | Effect |
|---|---|---|
| Attachment folders → 404 | `Require all denied` in five folders | Attachments, RFP uploads and call recordings are unreachable except through the app |
| Upload folders → no execution | `php_flag engine off`, `RemoveHandler` | An uploaded `.php` is never run. Third defence behind the extension allow-list and storage renaming |
| Dotfile block | *nothing — Apache does not do this either* | `/.git/`, `.env`, editor backups. See the note below |
| `survey.php` → 404 | `tickets/csat/.htaccess` | The CSAT survey is reachable only through `/csat` |
| PHP session flags | `php_value` in the root `.htaccess` | `HttpOnly`, `SameSite=Lax`, strict mode. **PHP-FPM ignores `.htaccess` entirely**, so these move into `fastcgi_param PHP_VALUE` |

> ⚠️ **The dotfile rule is not an Apache equivalent — it is an improvement.** `/.git/config` is served by *both* Apache and nginx today if you deployed with `git clone` into your web root. It exposes your commit history and often your remote credentials. The nginx config blocks it; on Apache you should block it yourself, or deploy from an export rather than a clone.

### Pretty URLs (safe to remove)

`/login`, `/logout`, `/forgot-password`, `/reset-password`, `/csat`, `/a/<token>` for asset QR labels, the REST API front controller, and 301s from the old `.php` URLs for existing bookmarks.

**FreeITSM does not depend on any of these.** Since [issue #68](https://github.com/edmozley/freeitsm/issues/68) every internal redirect points at a real file path that resolves with no rewriting at all. Delete the whole pretty-URL section and the application still works — the URLs just get uglier.

That is deliberate. An application should be able to find its own login page without a web-server rule telling it where to look.

---

## Gotchas

**`try_files` in the PHP block.** Debian's `snippets/fastcgi-php.conf` already contains `try_files $fastcgi_script_name =404;`. Adding another one in the `location ~ \.php$` block is a duplicate-directive error and nginx will refuse to start. The shipped config leaves it out for that reason.

**`client_max_body_size`.** nginx defaults to 1 MB and returns `413` on anything larger. FreeITSM accepts attachments up to 20 MB, so the config sets 25 MB. Symptom if you miss it: uploads fail silently in the browser for larger files only.

**PHP-FPM version.** `fastcgi_pass unix:/run/php/php8.2-fpm.sock` matches Debian/Ubuntu PHP 8.2. Check `ls /run/php/` and adjust.

**A `server` block that matches first.** If a default site is enabled, requests may never reach yours. `sudo rm /etc/nginx/sites-enabled/default` is the usual fix.

---

## What has been tested

The shipped config is **syntax-validated** (`nginx -t`) and its **security rules are verified behaviourally** against a real nginx container serving a real FreeITSM, with a negative control proving that plain nginx does serve the files the rules block.

🔴 **What has NOT been tested is a full end-to-end install on nginx with PHP-FPM.** The pretty-URL rewrites and the PHP handling are written to match the Apache rules one for one, but no signed-in session has been driven through them. If you run FreeITSM on nginx, please report anything that misbehaves — particularly around the REST API front controller and the OAuth callbacks, which are the fiddliest rules here.

---

## Related pages

- **[Root folder tidy](Root-Folder-Tidy)** — where the auth pages live and why
- **[Installation](Installation)** — the general install guide
- **[Security](Security)** — the wider security model
