# Changelog

All notable changes to this Ansible repository are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.1.2] — 2027-01-01

### Changed

- **postfix TLS ciphers**: on top of the `high` grade, explicitly exclude
  weak suites (anonymous, CBC+SHA1, ARIA, CAMELLIA, DHE/RSA key exchange,
  legacy bulk/hash ciphers) for both opportunistic and mandatory TLS. The
  `high` grade still permits these on OpenSSL 3.x; internet.nl/NCSC flag
  them as insufficient. What remains: AEAD over ECDHE + TLS 1.3.
- **postfix IPv6**: `mailserver_postfix_inet_protocols` ipv4 → all. The
  domain advertises an AAAA record, so IPv4-only mail was unreachable for
  IPv6 senders (internet.nl failure). Dovecot already listens on IPv6 and
  foomuuri's nftables inet-family rules cover IPv6.

## [1.1.1] — 2027-01-01

### Fixed

- **postfix TLS (regression from 1.1.0)**: reverted
  `smtpd_tls_ciphers` / `smtpd_tls_mandatory_ciphers` from the Mozilla
  "intermediate" cipher list back to the `high` grade. These parameters
  accept only grade names; the explicit list made postfix log
  `invalid cipher grade` on every connection and broke the STARTTLS
  handshake on submission/smtps — Roundcube and any SMTP client could not
  send mail (receiving was unaffected). The unused
  `mailserver_postfix_tls_ciphers` default is removed with it.
- **postfix hash maps built unconditionally**: `postmap` for `tls_policy`
  and `sasl_passwd` now runs as a regular task on every run. The
  notify-handlers alone were not reliable: a play that fails halfway drops
  the handler queue, and later runs see unchanged source files (no
  notify). This left `/etc/postfix/tls_policy.db` missing, so relay TLS
  policy lookups failed and outbound mail was deferred (`4.7.5`,
  "client TLS configuration problem").

## [1.1.0] — 2027-01-01

### Added

- New `webp_caching` role: server-side JPEG/PNG → WebP conversion for
  WordPress uploads (`cwebp` + per-minute cron), log file management with
  logrotate, and an Ansible-managed `.htaccess` block providing WebP content
  negotiation and browser caching headers. No WordPress plugins involved.
- New `fail2ban` role (playbook `fail2ban.yml`): declarative jails
  (`fail2ban_jails`) rendered into `jail.local`, native `nftables` ban
  action (own `inet f2b-table`, coexists with foomuuri), defaults tuned
  for a mail server (bantime 3600 / findtime 60 / maxretry 5) and a
  custom `wordpress` filter for the WordPress login/xmlrpc endpoints.
  Mail host jails: `postfix`, `postfix-sasl`, `dovecot`; web host jails:
  `apache-auth`, `wordpress`.
- fail2ban ban notifications: optional `mail-notify` action chained after
  the ban action; e-mails the admin on every ban via the local
  postfix/sendmail (no whois/logpath dependency, so the systemd-backend
  dovecot jail is covered too). Enable via `fail2ban_notify_email`;
  per-jail opt-out with `notify: false`.
- Rspamd spam filtering (`configure-rspamd.yml`): installed from the
  distribution with Redis for Bayes; runs as a milter on port 10026
  (prepended to `smtpd_milters`), does spam scoring + SPF/DKIM/DMARC
  verification and marks spam with `X-Spam-Flag: YES`. A global Dovecot
  sieve "before" script (`90-sieve.conf` + `10-spam-to-junk.sieve`,
  pre-compiled with `sievec`) files flagged mail into **Junk**.
- Postfix TLS relay policy: `smtp_tls_policy_maps = hash:/etc/postfix/tls_policy`
  enforcing `encrypt` towards the configured relay (`[mail.solcon.nl]:587`),
  with a `postmap` handler; `smtp_tls_security_level = may` remains as fallback.
- Dovecot quota (`90-quota.conf`): per-user default quota (1G, variable
  `mailserver_dovecot_default_quota`) + IMAP QUOTA extension; prevents
  disk exhaustion.
- Apache global access log (`CustomLog .../access.log vhost_combined`) —
  required by the fail2ban apache/wordpress jails.
- Role README: DKIM DNS-record sync procedure (manual DNS action), key
  rotation notes, milter `tempfail` vs `accept` trade-off, Spamhaus
  registration and DMARC `p=reject` follow-up.

### Changed

- **clamav-milter now listens on `127.0.0.1:8890`** (was 8891, colliding
  with OpenDKIM — see Fixed). `smtpd_milters` is now
  `inet:127.0.0.1:10026, inet:127.0.0.1:8890, inet:127.0.0.1:8891`.
- `milter_default_action` changed from `accept` to `tempfail`
  (fail-closed; configurable via `mailserver_postfix_milter_default_action`).
- Dovecot is IMAP-only: plain IMAP (143), POP3 (110/995) listeners
  removed; `mailserver_dovecot_protocols` is now `imap lmtp sieve`.
  ManageSieve stays on 4190 (deprecated port 2000 listener removed via
  the new `20-managesieve.conf` template).
- foomuuri `mail-services` macro (mail host): now `25, 465, 587, 993,
  4190` — port 143 removed (995 dropped with POP3), and 9001 removed
  (nothing listens on it; it was copied from a tubby1981 example macro,
  not a standard mail port).
- **Mailstack geconsolideerd op `srv.handigerecepten.nl`.** De oude,
  uitgefaseerde host `mail.handigerecepten.nl` (149.210.212.110) is uit
  de inventory gehaald en diens `host_vars/`-map is verwijderd. De mail
  fail2ban-jails (`postfix`, `postfix-sasl`, `dovecot`) zijn samengevoegd
  in `host_vars/srv.handigerecepten.nl/fail2ban.yml` naast de web-jails,
  en srv z'n foomuuri `mail-services`-macro is vervangen door de geharde
  expliciete-poorten versie hierboven. De mail-identiteit blijft
  `mail.handigerecepten.nl` (postfix `myhostname`; PTR van 46.224.49.181).
- `message_size_limit` lowered 50MB → 25MB (`26214400`) to match
  clamav-milter `MaxFileSize` so no message escapes virus scanning.
- OpenDKIM `MinimumKeyBits` 1024 → 2048.
- TLS cipher suites: explicit Mozilla "intermediate" list instead of
  `high` (`mailserver_postfix_tls_ciphers`).
- SpamAssassin: orphaned `master.cf` transport removed (rspamd is the
  active filter); spamd is kept installed but no longer wired in.

### Fixed

- **ClamAV-milter never ran**: it and OpenDKIM both bound
  `127.0.0.1:8891`, so clamav-milter crashed with "Address already in
  use" and incoming mail was never virus-scanned. Fixed by moving
  clamav-milter to 8890 and wiring it into `smtpd_milters`.
- **Spam filtering was not connected**: spamd ran but nothing used it
  (no `transport_maps`, empty `90-sieve.conf`, orphaned `master.cf`
  path). Replaced by the rspamd milter + sieve Junk filing described above.
- Removed dead `broken_sasl_auth_clients = yes` and
  `smtpd_sasl_local_domain = $myhostname` from `main.cf`; removed the
  obsolete saslauthd `/etc/postfix/sasl/smtpd.conf` (SASL is handled by
  Dovecot) and the legacy `dovecot` pipe transport in `master.cf`.
- clamd `LocalSocketMode` 666 → 660.

### Security

- Vault files (`vault/*.yml`) are no longer tracked by git; only the
  `vault/keep` placeholders remain. The `.gitignore` rules were fixed
  (a `vaults/` typo meant they never matched). The README now documents
  how to create and use the vaults.
- `auth-sql.conf.ext` (Dovecot, contains the DB password) is now mode
  `0640 root:dovecot` (was 0644 world-readable); the postfix `mysql-*`.
  cf files stay `0640 root:postfix` and `sasl_passwd` `0600 root`.
  All DB/relay passwords come from ansible-vault variables — no
  cleartext secrets in the repo.
- fail2ban brute-force protection for SMTP/IMAP (mail host) and
  Apache/WordPress (web server), see Added.

### Documentation

- DKIM DNS record is stale on the live server (1024-bit in DNS vs
  2048-bit on disk): documented as a required manual DNS update in the
  role README and via a deployment warning task.

## [1.0.7] — 2026-12-28

Repository-wide sync toward an idempotent, reproducible production stack:
all playbooks run clean under `--check --diff`, repeated runs are no-ops,
database migrations are version-guarded, tarball downloads are verified
against published sha256 checksums, and all secrets live exclusively in
vault-encrypted files.

Version targets now defined in role `defaults`/`vars`: PHP 8.6, Roundcube
1.7.7, PostfixAdmin 4.0.7, Postfix 3.10.13, Dovecot 2.4.1, OpenDKIM
2.11.0~beta2, ClamAV 1.4.6, SpamAssassin 4.0.1-5.

### Added

- **New `postfixadmin` role** (plus `postfixadmin.yml` playbook): deploys
  PostfixAdmin 4.0.7 (php84 build) from the upstream tarball with a
  verified sha256 checksum; DocumentRoot `public`; schema-version-guarded
  upgrade via `public/upgrade.php` (target schema 1852, repeated runs are
  no-ops); `public/installer.php` removed after upgrade; `config.local.php`
  template (mysqli, Argon2i password encryption via `doveadm pw -r 5`,
  bcrypt setup password from vault, default aliases, quota, `domain_path`,
  `special_alias_control`, backup) marked "Generated by Ansible"; version
  marker file for idempotent upgrade detection; database and configuration
  backups before every upgrade.
- **`apache`**: per-vhost IP allowlist for SSL vhosts (`ssl_ip_allowlist`,
  rendered as a `RequireAny` block including loopback; port 80 stays open
  for the ACME challenge); `http_redirect` (HTTP→HTTPS with a
  `/.well-known/acme-challenge/` exception); `ssl_vhost_managed_by_ansible`
  (the role manages the `-le-ssl.conf` vhost and requests certificates with
  `certbot certonly --webroot` when missing); optional `apache_enable_http2`
  and `apache_enable_expires` toggles (default off, configuration only).
- **`mailserver`**: dedicated `sa-compile` package (a separate package
  since Debian 13) and nightly cron
  `0 2 * * * sa-update && sa-compile && systemctl reload spamd`; target
  versions for postfix/dovecot/opendkim/clamav/spamassassin defined as
  variables in `vars/Debian-13.yml` (deliberately no hard `=version` pins,
  which would break unattended upgrades and clean `--check` runs as soon
  as a point release ships).
- **`php`**: `php_versions_to_remove` variable (default `[]`) to remove
  legacy PHP-FPM packages on demand.
- **Tooling**: `tools/backup-to-gitea.sh` (local-only, gitignored) mirrors
  the full repository — including gitignored, server-specific files — to a
  private Git remote, keeping the public remote free of infrastructure
  details.
- `CHANGELOG.md` (this file).

### Changed

- **`roundcube`**: upgrade path 1.6.7 → 1.7.7 from the upstream tarball
  (sha256-verified); version detection via the `VERSION` file; database
  migration via `bin/updatedb.sh --package=roundcube --dir=SQL`, guarded by
  the `system.roundcube-version` value; `installer/` removed after
  installation/upgrade; plugin set aligned with the target state (archive,
  zipdownload, managesieve, password, newmail_notifier,
  vcard_attachments); `config.inc.php` template cleaned up (duplicate
  `x_frame_options`, stray trailing `return $config;`); composer
  dependency installation disabled by default — the complete tarball
  already bundles `vendor/`.
- **`php`**: default PHP 8.6 via the Sury repository (Debian) or PPA
  (Ubuntu); repository setup rewritten from the deprecated `apt_key` +
  `apt_repository` modules to `deb822_repository` (.sources format with
  `Signed-By`; the legacy `.list` file is removed automatically;
  `python3-debian` added as a requirement); OPcache configuration aligned
  (128 MB, enabled — note: Sury ships OPcache inside `php8.6-common`;
  there is no `php8.6-opcache` package).
- **All roles**: fact references migrated from injected `ansible_*`
  variables to `ansible_facts['...']` (the `INJECT_FACTS_AS_VARS` default
  flips in ansible-core 2.24).
- **All roles**: `community.mysql.*` modules replaced by `ansible.mysql.*`
  (deprecation in community.mysql 6.0.0).
- **All roles**: comments and documentation translated to English.
- **`mariadb`**: host variables reconciled with the vault-defined databases
  and users; no role-logic changes required.
- **WordPress**: intentionally no dedicated role — the vhost (apache role)
  and database/user (mariadb role) cover the required scope; core, plugins
  and themes remain managed outside Ansible.

### Fixed

- **`apache`**: sites-enabled symlink tasks refused to replace stray
  regular files ("refusing to convert from file to symlink") — added
  `force: true` so the role self-heals manual copies back into symlinks to
  the Ansible-managed `sites-available` configuration.
- **`roundcube` / `postfixadmin`**: pre-upgrade backup tasks failed under
  `--check` because the backup directory is not actually created in check
  mode — backup actions are now skipped in check mode.
- **`hetzner_network_override`**: metadata probes crashed under `--check`
  (`uri` has no check-mode support) — probes now run with
  `check_mode: false` and the status reference is defensive; Hetzner
  metadata is parsed as YAML (the endpoint returns `text/plain`, not JSON);
  the `interfaces.j2` IPv6 stanza never rendered due to a typo'd variable
  name (a real run would have dropped the IPv6 configuration) — fixed;
  default `api_url` corrected.
- **`mailserver`**: dovecot version probe crashed under `--check` —
  `check_mode: false` plus a default guard; missing
  `Restart clamav-freshclam` handler added; `Restart spamd service`
  notifies renamed to the existing `Restart spamd` handler; `postmap
  sasl_passwd` notify corrected to the case-sensitive handler name
  `Postmap sasl_passwd`.
- **`mariadb`**: strict-boolean `when` fixes for ansible-core 2.22+
  (`mariadb_config_include_files | length > 0`; string-typed `mariadb_log`
  and `mariadb_log_error` conditions now use
  `| default('', true) | length > 0`).
- **`phpmyadmin`**: PHP version fact path corrected
  (`ansible_facts['ansible_local']['php']['php']['version']`).
- **`apache`**: `${APACHE_LOG_DIR}}}` typo in `vhost.conf.j2`.

### Security

- All credentials remain exclusively in vault-encrypted files
  (`vault/databases.yml`, `vault/mail.yml`, `vault/hetzner.yml`); no
  secrets in the repository.
- Tarball downloads are verified against published sha256 checksums.
- Database and configuration backups are taken before every upgrade.
- Roundcube `installer/` and PostfixAdmin `installer.php` are removed
  after installation/upgrade.