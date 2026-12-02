# 🗺️ Roadmap

| | Feature | Priority | Target | Progress |
|:-:|:--|:-:|:-:|:-:|
| 🔨 | [WP-CLI, developer tools and Companion hardening](#wp-cli-developer-tools-and-companion-hardening) | — | v0.2 | 1/5 |
| 📋 | [Multi-site operations and WooCommerce safety](#multi-site-operations-and-woocommerce-safety) | — | v0.3 | 0/2 |
| 📋 | [Import / export](#import--export) | — | v0.4 | 0/2 |
| 📋 | [Advanced local networking](#advanced-local-networking) | — | v0.5 | 0/1 |
| 💭 | [Ideas](#-ideas) | — | ? | — |
| ✅ | [Shipped](#-shipped) | — | v0.1.0–0.1.13 | 42/42 |
| 🚫 | [Not planned](#-not-planned) | — | — | — |

<sub>✅ Done · 🔨 In progress · 📋 Planned · 💭 Idea · 🚫 Not planned · Last updated: 2026-12-02</sub>

---

## 🔨 In progress

### WP-CLI, developer tools and Companion hardening
<sub>— · v0.2</sub>

- [ ] WP-CLI terminal: run `wp <args>` inside the Docker container from a VS Code terminal
- [ ] PHP version switching: pick `wordpress:php8.1-apache` / `php8.2` etc. and rebuild in place
- [x] Companion plugin real-world testing started (v0.1.13: a demo site, cron-noise bug found and fixed)
- [ ] Companion plugin tested on a few more live sites, plus a proper distribution zip (a WP.org-style listing later)
- [ ] Companion plugin file-level change detection: an on-demand server-side mtime/checksum sweep of `wp-content` for edits made over SFTP/FTP, which WP hooks can't see

## 📋 Planned

### Multi-site operations and WooCommerce safety
<sub>— · v0.3 · both promoted from the icebox</sub>

- [ ] Multi-server batch operations, especially bulk "Check for Changes" (Companion drift), so managing 20+ sites doesn't mean clicking through each one
- [ ] WooCommerce-aware URL rewrite: detect and correctly rewrite serialized cart/order/product metadata during pull/push (two live WooCommerce sites have never been through the local Docker flow, so this is a current risk)

### Import / export
<sub>— · v0.4</sub>

- [ ] Site import from a zip or backup: unzip a cPanel full backup or a WP export into `localPath`, import the DB, start local
- [ ] One-click staging push to a staging subdomain instead of production, with automatic URL rewriting

### Advanced local networking
<sub>— · v0.5</sub>

- [ ] Local SSL: a `mkcert` certificate and nginx reverse proxy so `https://sitename.localhost` works

## 💭 Ideas

From the icebox (no timeline):

- Xdebug support: not confident it's needed yet; revisit if PHP debugging becomes a real bottleneck
- Local git history: auto-commit the local folder after each pull for a revertable timeline; not confident it's needed yet

## ✅ Shipped

<details>
<summary>Show completed work</summary>

**Unreleased** · 2026-08-20 to 2026-12-01
- [x] Companion plugin client and credential manager fixes
- [x] Cover image in the README

**v0.1.9–v0.1.13** · 2026-07-03 · SSH hardening, site-discovery cleanup, Companion field-testing
- [x] New SSH layer (`SshClient.ts` + `sshConnect.ts`) with a Test Connection command; host keys pinned trust-on-first-use (SHA256 fingerprint, a mismatch refuses the connection)
- [x] Shared-docroot dedup in site discovery: domains pointed at another site's folder no longer show as duplicate WordPress sites
- [x] ESLint 9 flat config and a vitest suite (40 tests: `pathUtils`, `docrootDedup`, `DatabaseSyncer`, `semver`)
- [x] First real-world Companion validation: WP-Cron housekeeping (`cron`, `_transient_doing_cron`) no longer logged as drift (`is_ignored_option`, filterable via `localdock_companion_ignored_options`)
- [x] Companion version reporting and update detection: `checkCompanionDrift` prompts to re-provision an outdated copy
- [x] Self-update check for the dev workflow (`localdockCpanel.devRepoPath`, Check for Updates (Dev) command)
- [x] Refresh Sites reconciles local state (folder, `.localdock/manifest.json`, running containers) instead of leaving stale "pulled" sites
- [x] Trust a removable NTFS drive for Docker bind-mounts (`localdockCpanel.trustedRemovableDrives`)
- [x] Sites pulled under an old Local Sites Folder are treated as not pulled

**v0.1.2–v0.1.8** · 2026-06-24 · LocalDock Companion plugin + reliability
- [x] LocalDock Companion: a per-site WordPress plugin logging WP change events (`save_post`, `updated_option`, plugin activation, `switch_theme`, `add_attachment`, `wp_update_user`) to `wp_localdock_changelog` (rationale in `docs/localdock-companion-design-notes.md`)
- [x] Read-only REST endpoint (`/wp-json/localdock/v1/changes`), per-site API key, daily WP-Cron retention pruning (30 days by default, filterable)
- [x] Provision Companion Plugin command: SFTP upload, `wp-cli` activation when available, DB key readback, manual key fallback
- [x] Check for Changes (Companion Plugin) command: polls the changelog since the last pull and offers a one-click pull
- [x] Per-site Companion and API-key status in the sidebar tooltip
- [x] Pull-state gating (`needed`/`busy`/`ready`) centralized in `siteStatus.ts`
- [x] SFTP concurrency raised (transfers 5→20, directory walk 4→16)
- [x] `mkdir` reliability fix: checks for an existing remote directory with `stat`
- [x] Activity panel progress updates throttled (150 ms)

**v0.1.1** · security patch
- [x] DB passwords moved from plaintext `globalState` to encrypted `SecretStorage`
- [x] TLS certificate validation on by default for the cPanel HTTPS API
- [x] cPanel API `docroot` validated against a safe path pattern before SSH exec (command injection fix)

**v0.1.0** · 2026-06-19 · foundation
- [x] cPanel server management (add / edit / remove / test connection)
- [x] WordPress site auto-detection via SSH with a cPanel HTTPS API fallback
- [x] File pull (concurrent SFTP, MD5 manifest for change tracking)
- [x] File push, diff-only (added, modified, deleted)
- [x] Database pull via `mysqldump` over SSH
- [x] Database push with localhost → production URL rewrite (PHP serialize-safe)
- [x] Local Docker environment (WordPress + MySQL 8) with automatic port assignment
- [x] `wp-config.php` patching for local DB credentials and `WP_HOME`/`SITEURL`
- [x] Uploads proxy `.htaccess` so missing images fall through to production
- [x] `.htaccess` HTTPS-redirect sanitization so local HTTP works
- [x] Remote directory creation before file upload (fixes silent push failures)
- [x] Mailpit email capture with a web UI on `PORT+1`
- [x] Adminer database browser on `PORT+2`
- [x] Remote diff check (what changed on the server since last pull)
- [x] Local diff view (what changed locally vs. last pull)
- [x] Activity tree with progress reporting and cancellation
- [x] Credentials stored in VS Code SecretStorage (OS keychain)
- [x] Configurable exclude/include patterns for pull and push
- [x] Selective uploads sync (UAG, Elementor, Hummingbird, Astra CSS) without pulling all uploads

</details>

## 🚫 Not planned

- Blueprints: *the tool syncs existing production sites; it doesn't scaffold new ones from templates*
- Plesk / DirectAdmin support: *it's LocalDock for cPanel, not a generic panel tool*
- Live share / tunnel: *not needed*
- VSCode.dev / remote container support: *doesn't fit the workflow (local Docker + local MySQL + SSH)*
