# Ansible Role: fail2ban

Installs and configures [fail2ban](https://www.fail2ban.org/) with
declarative, Ansible-managed jails and the **native nftables ban action**.

## Why this role

- **Jails as data**: jails are defined in `fail2ban_jails` (a list of
  dicts) and rendered into `/etc/fail2ban/jail.local`. No hand-written
  jail stanzas to drift.
- **nftables, not iptables**: Debian 13 ships fail2ban 1.1, whose
  `nftables` action manages its **own** nftables table (`inet
  f2b-table`, hook `input`, priority `-1`). It is fully independent of
  the [foomuuri](../foomuuri) firewall tables, so:
  - foomuuri does not need to know about the jails;
  - banned IPs are `reject`ed on the jail's ports *before* foomuuri
    evaluates the packet (priority -1 runs early).
- **Defaults tuned for a mail server**: `bantime 3600`, `findtime 60`
  ("bansearch"), `maxretry 5` — overridable globally or per jail.

## Requirements

- Debian 12/13 (fail2ban 1.0.2 / 1.1.0 in the distribution)
- Root or sudo privileges

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `fail2ban_enabled` | `true` | Install and configure fail2ban |
| `fail2ban_packages` | `["fail2ban"]` | Packages to install |
| `fail2ban_bantime` | `3600` | Default ban duration (seconds) |
| `fail2ban_findtime` | `60` | Default findtime / "bansearch" window (seconds) |
| `fail2ban_maxretry` | `5` | Default maximum retries before a ban |
| `fail2ban_banaction` | `nftables` | fail2ban action (nftables table `f2b-table`) |
| `fail2ban_ignoreip` | `127.0.0.1/8, ::1` | Never-ban addresses — **add your admin IPs!** |
| `fail2ban_jails` | `[]` | List of jail definitions (see below) |
| `fail2ban_notify_email` | `""` | E-mail address for ban notifications; empty disables them (see "Ban notifications") |
| `fail2ban_notify_sender` | `""` | Sender for ban notifications (empty = `fail2ban@<fqdn>`) |

### Jail definition schema

```yaml
fail2ban_jails:
  - name: postfix            # required: jail name
    filter: postfix          # required: filter (params allowed: postfix[mode=auth])
    logpath: /var/log/mail.log   # log file(s); omit for systemd-backend jails
    backend: systemd         # optional: journal backend (uses filter journalmatch)
    port: 25,465,587         # optional: ports blocked for banned IPs
    bantime: 86400           # optional per-jail overrides
    findtime: 600
    maxretry: 10
    notify: false            # optional: false = this jail does not e-mail on bans
    options:                 # optional: any extra jail options
      some_option: value
```

## Shipped custom filter: `wordpress`

The role ships a custom filter `wordpress.conf` (deployed automatically
when a jail uses `filter: wordpress`). It matches the WordPress
endpoints that bots hammer, in the Apache access log (both `common` and
`vhost_combined` formats):

| Endpoint | Abuse caught |
|----------|--------------|
| `/wp-login.php` | login brute force (incl. lostpassword probes) |
| `/xmlrpc.php` | XML-RPC abuse (e.g. `system.multicall` brute force) |
| `/wp-comments-post.php` | comment-spam flooding |
| `/wp-signup.php` | mass registration abuse |
| `/wp-json/wp/v2/users` | REST user-enumeration (recon scanning) |
| `/?rest_route=/wp/v2/users` | the same, via the `?rest_route=` fallback |

Caveats:

- A *successful* login is also a `POST /wp-login.php` and a legitimate
  comment a `POST /wp-comments-post.php`, so the wordpress jail uses a
  higher `maxretry` (10 / 600s) than the mail jails. Keep your own IPs
  in `fail2ban_ignoreip`.
- The access log must exist: the apache role now writes a global
  `CustomLog .../access.log vhost_combined` (see `roles/apache`).
- For exact failed-login detection you could enable the WordPress
  `debug.log` and write a dedicated filter; the access-log heuristic
  catches the brute-force volume without that.
- Validate rule changes against the live log with:
  `fail2ban-regex '/var/log/apache2/*access.log' /etc/fail2ban/filter.d/wordpress.conf`
- If you ever open WordPress registration (multisite), revisit the
  `/wp-signup.php` rule.

## Ban notifications (e-mail)

Set `fail2ban_notify_email` to enable e-mail on every ban. The role then
deploys a small `mail-notify` action and chains it after the ban action in
`jail.local`:

```
action = %(action_)s mail-notify[dest="...", sender="..."]
```

- Delivered via the local `sendmail` (postfix) — no extra packages, no
  whois lookups, and it also works for systemd-backend jails (dovecot)
  that have no `logpath`.
- The destination should be a reachable mailbox. An external address goes
  out via the configured relay; a local `handigerecepten.nl` mailbox is
  delivered locally (more robust, no relay dependency).
- Sender defaults to `fail2ban@<fqdn>`; override with
  `fail2ban_notify_sender`.
- Noisy jails (e.g. `wordpress` during an attack) can be silenced per
  jail with `notify: false` — they then ban without e-mail.

Test delivery without waiting for a real attack:

```sh
fail2ban-client set postfix banip 203.0.113.1    # TEST-NET-3, safe
# ... check the mailbox ...
fail2ban-client set postfix unbanip 203.0.113.1
```

If no mail arrives, check `/var/log/fail2ban.log` for action errors and
`/var/log/mail.log` (or `journalctl -u postfix`) for delivery problems.

## Example: mail jails (now in `host_vars/srv.handigerecepten.nl/fail2ban.yml`)

The mail server was consolidated onto `srv.handigerecepten.nl`, so these
mail jails live in that host's `fail2ban.yml`, together with the web
jails shown in the next section:

```yaml
fail2ban_jails:
  - name: postfix
    filter: postfix
    logpath: /var/log/mail.log
    port: 25,465,587
  - name: postfix-sasl
    filter: postfix[mode=auth]
    logpath: /var/log/mail.log
    port: 465,587
  - name: dovecot
    filter: dovecot
    backend: systemd
    port: 993,4190
```

Note: SMTP AUTH is handled by Dovecot (`smtpd_sasl_type = dovecot`), so
failed auth attempts surface in both the Dovecot journal (the `dovecot`
jail) and, as SASL warnings, in `/var/log/mail.log` (the `postfix-sasl`
jail). Both are enabled for redundancy.

## Example: web server (`host_vars/srv.handigerecepten.nl/fail2ban.yml`)

```yaml
fail2ban_jails:
  - name: apache-auth
    filter: apache-auth
    logpath: /var/log/apache2/*error.log
    port: 80,443
  - name: wordpress
    filter: wordpress
    logpath: /var/log/apache2/*access.log
    port: 80,443
    bantime: 86400
    findtime: 600
    maxretry: 10
```

## Usage

```sh
ansible-playbook fail2ban.yml            # all hosts (per-host host_vars decide the jails)
ansible-playbook fail2ban.yml -l mail.handigerecepten.nl
```

## Verification

```sh
fail2ban-client status                # lists all jails
fail2ban-client status postfix        # per-jail stats
fail2ban-client status wordpress
nft list table inet f2b-table         # the bans (managed by fail2ban, not foomuuri)
```

## Troubleshooting

- **Bans not taking effect while foomuuri runs**: both use nftables but
  different tables. If a future foomuuri change alters chain priorities,
  verify with `nft list ruleset` that `f2b-table`'s input chain is
  evaluated; the action's `chain_priority` can be overridden via
  `/etc/fail2ban/action.d/nftables-common.local`.
- **Locked yourself out**: add your IP to `fail2ban_ignoreip` and re-run,
  or `fail2ban-client set <jail> unbanip <ip>`.

## License

MIT
