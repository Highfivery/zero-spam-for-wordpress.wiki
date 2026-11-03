# Upgrading to 6.0

Zero Spam for WordPress 6.0.0 replaces the 5.x admin screens with a new **Zero Spam** menu. Protection works as before and the requirements are unchanged: **PHP 8.2 or newer and WordPress 6.9 or newer**. This page lists what to check after updating from 5.7.x, what developers need to know, and how to go back to 5.7.14 if you have to.

The full list of changes is in the [changelog](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/CHANGELOG.md) (`## v6.0.0`).

## Where everything moved

Zero Spam now has its own menu, just below *Comments*, with Overview, Activity, Rules, Protection, Settings and Help. After updating, the Overview shows a **What's new in 6.0** tile that walks each administrator through the changes.

| 5.x screen | 6.0 page |
|---|---|
| Dashboard → Zero Spam (Reports) | Zero Spam → Activity → Reports |
| Dashboard → Zero Spam → Log | Zero Spam → Activity |
| Dashboard → Zero Spam → Blocked IPs / Blocked Locations | Zero Spam → Rules → Blocked IPs / Blocked locations |
| Settings → Zero Spam, a module's tab | Zero Spam → Protection, that module's card (other plugins' sections are on the Integrations tab) |
| Settings → Zero Spam → Settings | Zero Spam → Settings |
| Settings → Zero Spam → API Monitoring / Debug | Zero Spam → Settings → API monitoring / Debug |
| Settings → Zero Spam → Import/Export, Error Log | Zero Spam → Settings → Import & errors |
| Settings → Zero Spam → Documentation | Zero Spam → Help |
| IP Whitelist setting | Zero Spam → Rules → Allowed IPs (now called the **IP Allowlist**; the option key `ip_whitelist` is unchanged) |
| Network Admin → Settings → Zero Spam Network | Network Admin → Zero Spam (its tabs; Import/Export is the `io` tab) |
| Network Admin → Settings → Zero Spam Stats | Network Admin → Zero Spam → Network stats |

**Old links and bookmarks still work.** Each 5.x admin address redirects (302) to the page that replaced it, with its filters carried over where 6.0 has them (for example the log's type, country, search, page and sort, or the network stats period). A link to a single setting opens that setting. The custom start and end dates of the old Network Stats screen have no 6.0 equivalent and are dropped. Users who may not open the new page get WordPress's usual permission error, as before.

The welcome, "review your settings", API monitoring and Enhanced Protection offer notices are gone: first-run setup, What's new and the **Compare levels** drawer on Protection replace them.

## Settings to review after updating

Some settings take effect for the first time in 6.0. Look at each of these:

* **API alert thresholds** (*Settings → API monitoring*): Quota Warning, Quota Critical, Usage Spike, High Error Rate and Slow API Response now decide when an alert is raised. Before, fixed values were used and the settings were ignored. The defaults are the old fixed values, so nothing changes until you change one. Stored values outside the allowed range are brought into range once.
* **Quota Reset Date** (*Settings → API monitoring*): now repeats every month and decides the quota period. Quota alerts are sent once per period instead of on every hourly check, and a used-up quota now raises the Quota Critical alert.
* **Delete Data on Uninstall** (*Settings → Logging & data*): now decides whether deleting the plugin removes its data, and covers all of it (settings, tables, preferences and the error log). It is turned on for every site during the update, which matches 5.x (5.x always deleted everything). Turn it off if you want to keep your data for a reinstall.
* **Disable XML-RPC** and **Hide the WordPress Version** (*Protection → Detection → Security*): Zero Spam always did both; they are now switches, on by default. Turn off Disable XML-RPC if you use the WordPress mobile app or Jetpack.
* **Stop Forum Spam**: registration protection now actually works on single sites, and usernames are no longer sent or checked (the service lists many common first names, which blocked real people). Only email and IP addresses are looked up, and answers are cached.
* **Zero Spam News** (*Settings → General*): Zero Spam's admin screens show articles and security notices from zerospam.org (downloaded at most every six hours, with no site or visitor data sent). It is on by default; turn it off there, or with the [`zerospam_news_feed_enabled`](Hooks#zerospam_news_feed_enabled) filter.

### Google Maps API key removed

The detection details now link to Google Maps ("Open in Google Maps") instead of embedding a map, so the Google Maps API key is no longer used. The update deletes the key from every site, the network settings and custom network templates, and the Google Maps section is gone. A copy of your 5.x settings, including the key, is kept until 6.1 (see [Going back to 5.7.14](#going-back-to-5714)).

### Blocks without a start date

Permanent blocks saved without a start date (from 5.x, imports or hand-written rows) now always apply. Before, including in 5.7.14, they only applied now and then. If you have old blocks you had forgotten about, review *Rules → Blocked IPs* and *Blocked locations*. Loopback addresses (127.0.0.0/8, `::1`) can no longer be blocked; a 5.x block of one can still be edited or removed.

## Multisite

* **The IP Allowlist follows the network.** 5.x stored an empty IP Allowlist on a site every time its settings were saved, and a stored value counts as the site's own. That kept most sites from ever using the network's list. The update removes a site's stored *empty* allowlist once, so the site follows the network's list. Sites whose list has entries keep it. On *Rules → Allowed IPs* a site that follows the network sees the network's list read-only, with **Customize for this site** to start its own.
* **Precedence is unchanged:** a locked network value, then the site's own value, then the network default, then the plugin default.
* **Applying the recommended settings** (setup, Settings, WP-CLI) now stores only the settings that have a recommended value, so it no longer turns network defaults into site settings.
* **"Apply to all sites"** on the new network page makes sites that changed an unlocked network setting follow the network again, and every later change to it. Their own license and API keys and webhook address are kept. (The `apply-all` WP-CLI command and REST modes `all`, `locked_only` and `defaults_only` still copy network values into sites.)
* **Built-in templates** (Strict, Balanced and Relaxed Protection) now use real setting keys. 18 keys that matched no setting are removed from the network settings and custom templates, with an audit entry.
* **Keys stay secret.** License keys, API keys and webhook addresses are never shown in full on the network page, in exports, in the audit log or in settings change emails.
* **Installs with several networks:** 5.x network audit entries and custom templates had no network. On update they all move to the main network; the other networks start with an empty audit log and no custom templates.
* **New:** network-wide IP blocks (Network stats → **Block network-wide**), checked on every site after the site's own blocks. A site's IP Allowlist still lets the address in.

## For developers

### Deprecated hooks (removed in 7.0)

These hooks were fired only by the 5.x screens, which are gone, so **they no longer fire**. A callback on one raises a deprecation notice in the admin (shown with `WP_DEBUG`). Details on the [Hooks](Hooks#deprecated-hooks) page.

| Hook | Use instead |
|---|---|
| `zerospam_settings_page_top` | Nothing: there is no settings page to print on. |
| `zerospam_setting_field_before` | Nothing. |
| `zerospam_setting_field_after` | Nothing. |
| `zerospam_setting_field_disabled` | `zerospam_settings` (network locks are applied for you). |
| `zerospam_google_map` | Nothing: the details link to Google Maps. |
| `zerospam_display_promo_notice` | Nothing: the promo notice was removed. |
| `zerospam_promo_notice_displayed` | Nothing. |
| `zerospam_promo_notice_dismissed` | Nothing. |
| `zerospam_promo_notice_clicked` | Nothing. |

New filters: [`zerospam_block_page_template`](Hooks#zerospam_block_page_template) and [`zerospam_news_feed_enabled`](Hooks#zerospam_news_feed_enabled). `zerospam_settings` entries accept new optional keys (`default`, `secret`, `lockable`, `area`, `group`, `depends_on`, `order`).

### Deprecated AJAX actions and form handlers (removed in 6.1)

The 5.x screens' AJAX actions and form handlers still answer for one release. Each checks the same capability and nonce as before, raises a deprecation notice, and does its work through the REST route that replaced it. Move your code to the REST routes (see [REST API](REST-API)) before 6.1:

* **14 AJAX actions:** `zerospam_network_set_setting`, `zerospam_network_lock_setting`, `zerospam_network_unlock_setting`, `zerospam_network_apply_all`, `zerospam_network_reset_site`, `zerospam_network_get_comparison`, `zerospam_network_export`, `zerospam_network_import`, `zerospam_network_apply_template`, `zerospam_network_save_template`, `zerospam_network_delete_template`, `zerospam_network_save_notification_settings`, `zerospam_network_toggle_notifications` and `zerospam_export_network_stats`.
* **4 form handlers:** `admin_action_add_blocked_ip`, `admin_action_import_settings`, `admin_post_zerospam_refresh_htaccess` and `admin_post_zerospam_remove_admin_safe_ip`.
* The `zerospam-action` links `autoconfigure`, `dismiss-settings-review-notice` and `dismiss-api-monitoring-notice` still work, deprecated, until 6.1.
* The dashboard widget's `zerospam_refresh_dashboard` AJAX action stays registered but is deprecated; use `GET zero-spam/v1/stats/timeseries`.
* The Enhanced Protection promo's two AJAX actions were removed with the promo.

### Other changes

* The 5.x network copy of the REST settings (`zero-spam-network-zerospam`) is merged into `zerospam_network_settings` once per network and then left unused for a downgrade. It is removed in 6.1.
* The `zero_spam_rest_settings_whitelist` filter now also runs, when a request is handled, with every setting of the registry that holds a value. Remove a key to keep that setting out of the REST API.
* Detections made by the Zero Spam network check are logged with their own reason (`failed` = `zero_spam`) instead of the "High Confidence Score: N%" sentence.
* `zerospam_types` entries: only `label` is read; `color` is no longer used.

## Going back to 5.7.14

Before 6.0 changes anything, it copies each site's 5.x Zero Spam settings into the option `zerospam_backup_5x` (and the network's into a site option of the same name). The copy is kept, unused, until 6.1. There is no button to restore it; it is there so nothing is lost.

If you need to go back:

1. **Back up your database.**
2. **Don't delete the plugin from the Plugins screen.** Deleting runs the uninstall routine, which removes all Zero Spam data while **Delete Data on Uninstall** is on (the default). Replace the files instead:
   * with WP-CLI: `wp plugin install zero-spam --version=5.7.14 --force`
   * or download [zero-spam.5.7.14.zip](https://downloads.wordpress.org/plugin/zero-spam.5.7.14.zip) (also under *Advanced View → Previous versions* on the [plugin page](https://wordpress.org/plugins/zero-spam/advanced/)) and upload it on *Plugins → Add New → Upload Plugin*, choosing to replace the current version.
3. Turn off automatic updates for Zero Spam if you use them, or it will update itself again.

What to expect in 5.7.14 afterwards:

* The 5.x screens come back with your settings, blocks and log.
* Network-wide blocks are not checked (5.7.14 doesn't know them), and the XML-RPC and WordPress version switches are ignored (5.7.14 always disables XML-RPC and hides the version).
* The Google Maps key stays deleted; enter it again if you want the map.
* 5.7.14 deletes all its data when you delete the plugin, whatever the Delete Data on Uninstall setting says.
* When you update to 6.0 again, its one-time changes are not repeated.

If something in 6.0 made you go back, please tell us on the [support forum](https://wordpress.org/support/plugin/zero-spam/) so we can fix it.
