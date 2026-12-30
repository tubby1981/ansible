# Ansible Role: webp_caching

Server-side JPEG/PNG → WebP conversion for WordPress uploads, plus Apache
browser caching. Purely server-side: no WordPress plugins, no cache plugins.

## Requirements

- Debian 13 (trixie) or Ubuntu; Apache 2.x installed (e.g. via the `apache`
  role)
- `mod_rewrite` and `mod_headers` — the role enables them when missing
- WordPress with an `.htaccess` containing the `# BEGIN WordPress` markers

## Role Variables

All variables are defined in `defaults/main.yml` and can be overridden:

| Variable | Default | Description |
|---|---|---|
| `wp_docroot` | `/var/www/handigerecepten.nl` | WordPress document root |
| `webp_quality` | `80` | cwebp quality (0–100) |
| `webp_parallel` | `4` | Parallel cwebp worker processes (`xargs -P`) |
| `webp_log` | `/var/log/webp-convert.log` | Conversion log file |
| `webp_cron_user` | `www-data` | User the conversion script runs as |

## What it manages

- The `webp` package (provides `cwebp`).
- `/usr/local/bin/webp-convert-uploads.sh` — converts new/changed uploads to
  WebP every minute via cron. Sources without a `.webp` (or with a `.webp`
  older than the source, covering re-uploads) are converted; failed
  conversions are cleaned up and logged.
- `/etc/cron.d/webp-convert-uploads` — per-minute cron job as
  `{{ webp_cron_user }}`.
- `/etc/logrotate.d/webp-convert-uploads` and the log file itself (correct
  ownership). `logrotate` runs as root on Debian, so no `su` lines are
  needed; the script opens the log per run, so `create` after rotation works
  without `copytruncate`.
- An Ansible-managed block in `{{ wp_docroot }}/.htaccess`, inserted **before**
  the `# BEGIN WordPress` markers (never inside them — WordPress rewrites
  that section): WebP negotiation via the `Accept` header for uploads, and
  `Cache-Control` headers (images/fonts 1 year, CSS/JS 30 days). Dynamic theme
  files (`css/main-color.css.php`) end in `.php` and are not matched.

Note: `blockinfile` runs with `backup: true`, so timestamped `.htaccess`
backups accumulate in the document root; remove them periodically if desired.

`.htaccess` changes need no Apache restart (read per request); a restart is
only triggered when the Apache modules change.

## Adopting on an existing server

If manual (unmanaged) WebP/caching blocks already exist in `.htaccess`, remove
them **before** the first run, otherwise the rules will be duplicated. The
one-time backfill of an existing image library is optional: run the same
find/cwebp logic once (`find {{ wp_docroot }}/wp-content/uploads -type f
\( -iname '*.jpg' -o -iname '*.png' \)` through the script logic); the cron
job keeps everything up to date afterwards.

## Verification

```bash
# 1. Is the logrotate config syntactically valid?
logrotate -d /etc/logrotate.d/webp-convert-uploads

# 2. Cache headers on a static asset?
curl -sI https://www.handigerecepten.nl/wp-content/uploads/<path>/example.jpg \
  | grep -i cache-control
#   expected: Cache-Control: public, max-age=31536000

# 3. WebP negotiation?
curl -s -H 'Accept: image/webp' -o /dev/null -w '%{content_type}\n' \
  https://www.handigerecepten.nl/wp-content/uploads/<path>/example.jpg
#   expected: image/webp
curl -s -o /dev/null -w '%{http_code}\n' \
  https://www.handigerecepten.nl/wp-content/uploads/<path>/example.jpg
#   without Accept webp: 200 (original jpg)

# 4. Does the script run without errors?
sudo -u www-data /usr/local/bin/webp-convert-uploads.sh && echo OK
tail -5 /var/log/webp-convert.log
```

After **every** `.htaccess` change, immediately curl the homepage and an image
URL and check `/var/log/apache2/handigerecepten.nl_error.log`: a broken
rewrite rule shows up as a 500.

## Hard constraints (do not do)

- **No `mod_http2`**: incompatible with mpm_prefork + mod_php (AH10034, Apache
  crashes). HTTP/2 only after migrating to an event MPM + php-fpm, or via a
  reverse proxy (Varnish).
- **No APCu/Redis** object-cache drop-ins on this workload (marginal gain,
  extra risk).
- **No MariaDB query cache** (removed; disabled for the same reason as
  APCu/Redis).
- **No WordPress caching plugins** — explicit owner preference. (WP-Optimize
  may stay installed, but its page cache remains off.)

## Testing

```bash
yamllint roles/webp_caching webp_caching.yml
ansible-lint roles/webp_caching webp_caching.yml
ansible-playbook -i inventory/hosts.yml webp_caching.yml --syntax-check
ansible-playbook -i inventory/hosts.yml webp_caching.yml --check --diff \
  --limit srv.handigerecepten.nl
```

After a real run, a second run must report zero changes (idempotency).

## License

MIT