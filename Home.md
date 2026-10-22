# Zero Spam for WordPress — User Guide

Thanks for choosing [Zero Spam for WordPress](https://wordpress.org/plugins/zero-spam/). It takes less than a minute to install, activate and protect your site from spam and malicious submissions, with no captchas and no moderation queue.

**Requirements:** WordPress 6.9 or newer, PHP 8.2 or newer.

## Getting started

1. Install and activate the plugin from *Plugins → Add New*.
2. Go to *Settings → Zero Spam* and click **Use Recommended Settings** (or run `wp zerospam autoconfigure`). Enable any supported plugins first so their protection is switched on too.
3. Open *Dashboard → Zero Spam* to see what is being blocked. The **Log** explains every detection; **Blocked IPs** and **Blocked Locations** let you add your own blocks.

Each settings tab describes what it does in plain language and shows a recommended value. The **Documentation** tab inside the plugin covers the REST API, network settings and API usage monitoring in detail.

## What gets protected

* WordPress comments, registration and login (including `wp-login.php` and XML-RPC for blocked IPs).
* Form plugins: Gravity Forms, Contact Form 7, WPForms, Formidable Forms, Fluent Forms and Elementor Pro forms; wpDiscuz comment forms through the David Walsh check.
* WooCommerce registration and checkout, GiveWP donations, ProfilePress registrations, Mailchimp for WordPress sign-ups.
* Optional IP and email reputation checks: the [Zero Spam](https://www.zerospam.org) Enhanced Protection API, Stop Forum Spam and Project Honeypot, plus geolocation providers for country, region and city blocking.

Protection for a third-party plugin is only loaded while that plugin is active.

## Locked out?

Try these in order (details in the [FAQ](FAQ#i-blocked-myself-how-do-i-get-back-in)):

1. **Emailed rescue link.** On the blocked page, open **Help for site owners**, enter an administrator's email address and press **Email me a rescue link**. Open the link and press **Let me back in** to bypass all checks in that browser for one hour.
2. **Rescue key.** Define `ZEROSPAM_RESCUE_KEY` in `wp-config.php`, then visit any page with `?zerospam_rescue=your-key`:

   ```php
   define( 'ZEROSPAM_RESCUE_KEY', 'a-long-random-secret' );
   ```

3. **Rename the plugin folder.** Rename `wp-content/plugins/zero-spam` over FTP, log in, then rename it back.

Once in, add your IP to **IP Whitelist**. The IP address of the administrator who activates or updates the plugin is saved automatically and never locked out; you can see it under *Settings → Zero Spam → IP Whitelist*. Logged-in users are never blocked.

## Multisite

Network-activate the plugin to get **Zero Spam Network** and **Zero Spam Stats** under *Network Admin → Settings*. Network defaults apply to every site, individual sites can override them, and a network administrator can **lock** a setting so no site can change it. Locked settings appear with a "Locked by Network Admin" badge on each site's settings page. See the [Hooks](Hooks) page and the in-plugin Documentation tab for the details, including the REST and WP-CLI behaviour for locked settings.

## WP-CLI commands

### Site commands

| Command | What it does |
|---|---|
| `wp zerospam autoconfigure` | Applies the recommended settings. |
| `wp zerospam settings` | Lists every setting and its current value. |
| `wp zerospam set --<setting_key>=<value> [...]` | Updates one or more settings. On a network site, a setting locked by the network administrator is refused with a warning and a non-zero exit code. |
| `wp zerospam regenerate-honeypot` | Generates a new honeypot field name. |
| `wp zerospam update-blocked-domains --recommended` | Replaces the blocked email domains with Zero Spam's recommended list. Also accepts `--domains="a.com\nb.com"`, `--file=<path>` and `--append`. |
| `wp zerospam api_usage [--period=today\|yesterday\|week\|month\|all] [--format=table\|json\|csv\|yaml] [--scope=site\|network]` | Shows Zero Spam API usage statistics. |

### Network statistics (multisite)

| Command | What it does |
|---|---|
| `wp zerospam network_stats [--period=...] [--format=...]` | Network-wide detection statistics. |
| `wp zerospam site_rankings [--limit=10] [--period=...] [--format=...]` | Sites ranked by detections. |
| `wp zerospam multi_site_attackers [--min-sites=2] [--days=7] [--format=...]` | IPs seen on several sites. |
| `wp zerospam backfill_stats [--days=30]` | Rebuilds the daily aggregates. |

### Network settings (multisite)

| Command | What it does |
|---|---|
| `wp zerospam network-settings list [--format=...]` | Lists the network settings. |
| `wp zerospam network-settings show <key>` | Shows one setting, its value and whether it is locked. |
| `wp zerospam network-settings set <key> <value> [--lock]` | Sets a network default, optionally locking it. |
| `wp zerospam network-settings lock <key>` / `unlock <key>` | Locks or unlocks a setting. |
| `wp zerospam network-settings apply-all [--force] [--mode=all\|locked_only\|defaults_only] [--sites=2,5]` | Pushes network values to sites. |
| `wp zerospam network-settings reset <site_id>` | Removes a site's overrides. |
| `wp zerospam network-settings status` / `compare` / `overrides` | Reports on the network, differences between sites, and which sites override what. |
| `wp zerospam network-settings export` / `import <file> [--mode=merge\|replace\|add_only]` | Backs up and restores network settings as JSON. |
| `wp zerospam network-settings audit` | Shows the network settings audit log. |
| `wp zerospam network-settings template-list` / `template-apply <slug> [--scope=network\|sites] [--lock] [--sites=...]` / `template-create` / `template-delete` | Manages settings templates. |

## REST API

Authenticate with an [Application Password](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/). All routes live under `/wp-json/zero-spam/v1/`.

| Route | Who | Purpose |
|---|---|---|
| `GET`/`PATCH /settings?scope=site\|network\|resolved` | `manage_options` (site), `manage_network_options` (network) | Read and update settings; `dry_run=1` validates without saving. On a network site, a `PATCH` that includes a locked setting is refused with `403 rest_setting_locked` and `data.locked_keys`; each entry in `changes` carries `source: "site"` or `"network_default"`. |
| `GET /api-usage`, `GET /api-usage/export` | `manage_options` | API usage statistics (API Monitoring must be enabled). |
| `/network-settings` and sub-routes (`/{key}`, `/{key}/lock`, `/{key}/unlock`, `/apply-all`, `/site/{id}`, `/site/{id}/reset`, `/compare`, `/status`, `/audit`, `/export`, `/import`, `/templates`, `/templates/{slug}`, `/templates/{slug}/apply`) | `manage_network_options` | Everything the Network Settings pages do. |

`GET /wp-json/zero-spam/v5/davidwalsh-key` is public by design: it hands out the short-lived, per-visitor key the David Walsh check needs on cached pages.

Full request and response examples are in the plugin's **Documentation → REST API** tab.

## More

* [Hooks](Hooks) — every filter and action the plugin provides.
* [FAQ](FAQ)
* [Changelog](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/readme.txt) (the `== Changelog ==` section of readme.txt)
* [Contributing](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/AGENTS.md) for how the project is developed and tested.
* Security issues: [Patchstack Vulnerability Disclosure Program](https://patchstack.com/database/vdp/zero-spam).
