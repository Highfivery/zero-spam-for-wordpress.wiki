Zero Spam for WordPress provides WordPress filters and actions so other plugins, themes and must-use plugins can change how it works without editing its files. You can identify visitors behind your own proxies, add your own block checks and form checks, add settings, change the blocked page, change what the REST API exposes, change log entries, and respond to detections or multisite settings changes. Most hooks start with `zerospam_`. A few older and REST hooks start with `zero_spam_`. This page covers **version 6.0.0** and lists every hook the plugin fires: **44 filters and 14 actions**, plus the [deprecated hooks](#deprecated-hooks) that no longer fire. Each entry gives the file it fires from, so you can read the code around it.

*Zero Spam → Help → Hooks and REST* in your site lists the most used hooks with a one-line description; this page is the full reference. For the REST API, see [REST API](REST-API).

> **Changes in 6.0.0**
> - The 5.x admin screens were replaced, so nine hooks they fired no longer fire and are [deprecated](#deprecated-hooks) (removed in 7.0): `zerospam_settings_page_top`, `zerospam_setting_field_before`, `zerospam_setting_field_after`, `zerospam_setting_field_disabled`, `zerospam_google_map`, `zerospam_display_promo_notice`, `zerospam_promo_notice_displayed`, `zerospam_promo_notice_dismissed` and `zerospam_promo_notice_clicked`. A callback on one raises a deprecation notice in the admin.
> - The 5.x screens' 14 AJAX actions and 4 form handlers are [deprecated shims](#deprecated-ajax-actions-and-form-handlers), removed in 6.1.
> - New filters: [`zerospam_block_page_template`](#zerospam_block_page_template) and [`zerospam_news_feed_enabled`](#zerospam_news_feed_enabled).
> - [`zerospam_settings`](#zerospam_settings) entries accept new optional keys (`default`, `secret`, `lockable`, `area`, `group`, `depends_on`, `order`) that place a setting in the 6.0 admin.
> - [`zero_spam_rest_settings_whitelist`](#zero_spam_rest_settings_whitelist) now also runs with every setting of the registry.
> - [`zerospam_types`](#zerospam_types) and [`zerospam_failed_types`](#zerospam_failed_types) label detections on *Zero Spam → Activity*; a type's `color` is no longer used.
> - [`zerospam_detection_title`](#zerospam_detection_title) is no longer applied by Zero Spam itself: the blocked comment page now uses the blocked page templates.
>
> Earlier changes: 5.7.14 added nine login, visitor IP and lockout hooks and made [`zerospam_trusted_proxies`](#zerospam_trusted_proxies) accept CIDR ranges; `zerospam_loaded` and `zerospam_init` were removed (use `plugins_loaded` or `init`); in 5.7.9 the WooCommerce filters `zerospam_process_woocommerce_*` were renamed `zerospam_preprocess_woocommerce_*`.

## Contents

- [Priorities](#priorities)
- **Filters**
  - [IP address and access](#filters-ip-address-and-access): [`zerospam_get_ip`](#zerospam_get_ip), [`zerospam_trusted_proxies`](#zerospam_trusted_proxies), [`zerospam_allow_private_forwarded_ip`](#zerospam_allow_private_forwarded_ip), [`zerospam_shared_ip_warning`](#zerospam_shared_ip_warning), [`zerospam_trust_country_headers`](#zerospam_trust_country_headers), [`zerospam_cloudflare_ip_ranges`](#zerospam_cloudflare_ip_ranges), [`zerospam_access_checks`](#zerospam_access_checks), [`zero_spam_ip_address_details`](#zero_spam_ip_address_details)
  - [Settings](#filters-settings): [`zerospam_settings`](#zerospam_settings), [`zerospam_setting_sections`](#zerospam_setting_sections)
  - [Detection and forms](#filters-detection-and-forms): [`zerospam_preprocess_*`](#zerospam_preprocess_), [`zerospam_excluded_fields`](#zerospam_excluded_fields), [`zerospam_davidwalsh_selectors`](#zerospam_davidwalsh_selectors), [`zerospam_detection_message`](#zerospam_detection_message), [`zerospam_detection_title`](#zerospam_detection_title), [`zerospam_types`](#zerospam_types), [`zerospam_failed_types`](#zerospam_failed_types)
  - [Login](#filters-login): [`zerospam_login_skip_check`](#zerospam_login_skip_check), [`zerospam_login_intent_ttl`](#zerospam_login_intent_ttl)
  - [Blocked page, lockout rescue and .htaccess](#filters-blocked-page-lockout-rescue-and-htaccess): [`zerospam_block_page_template`](#zerospam_block_page_template), [`zerospam_rescue_form_enabled`](#zerospam_rescue_form_enabled), [`zerospam_rescue_email_via_cron`](#zerospam_rescue_email_via_cron), [`zerospam_admin_safe_ip_enabled`](#zerospam_admin_safe_ip_enabled), [`zerospam_htaccess_file`](#zerospam_htaccess_file)
  - [Admin screens](#filters-admin-screens): [`zerospam_dashboard_widget_visible`](#zerospam_dashboard_widget_visible), [`zerospam_documentation_sections`](#zerospam_documentation_sections), [`zerospam_news_feed_enabled`](#zerospam_news_feed_enabled)
  - [REST API](#filters-rest-api): [`zero_spam_rest_settings_read_capability`](#zero_spam_rest_settings_read_capability), [`zero_spam_rest_settings_update_capability`](#zero_spam_rest_settings_update_capability), [`zero_spam_rest_settings_whitelist`](#zero_spam_rest_settings_whitelist)
  - [Logging](#filters-logging): [`zerospam_log_record`](#zerospam_log_record)
  - [Other filters](#filters-other): [`zerospam_countries`](#zerospam_countries)
- **Actions**
  - [Detections](#actions-detections): [`zero_spam_flagged_attempt`](#zero_spam_flagged_attempt), [`zero_spam_detection`](#zero_spam_detection), [`zerospam_share_detection`](#zerospam_share_detection)
  - [Login](#actions-login): [`zerospam_login_checks_waived`](#zerospam_login_checks_waived)
  - [Network settings (multisite)](#actions-network-settings-multisite): [`zerospam_network_setting_enforced`](#zerospam_network_setting_enforced), [`zerospam_network_setting_overridden`](#zerospam_network_setting_overridden), [`zerospam_network_setting_default`](#zerospam_network_setting_default), [`zerospam_network_settings_applied`](#zerospam_network_settings_applied)
  - [Updates](#actions-updates): [`zerospam_plugin_updated`](#zerospam_plugin_updated)
  - [Form scripts](#actions-form-scripts): [`zerospam_*_scripts`](#zerospam__scripts)
- [Deprecated hooks](#deprecated-hooks)
- [Deprecated AJAX actions and form handlers](#deprecated-ajax-actions-and-form-handlers)
- [Scheduled events](#scheduled-events)

---

## Priorities

Zero Spam builds its settings by running the `zerospam_settings` filter, and the [Network Settings Developer Guide](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/NETWORK_SETTINGS_DEVELOPER_GUIDE.md) sets this order of priorities:

| Priority | Who uses it |
|---|---|
| `10` | Zero Spam modules add their settings (the WordPress default). |
| `100` | Multisite network management applies network defaults and locked values (`Network_Settings::resolve_all_settings()`). |
| `200`–`500` | Your code, when it must override network values. |

A callback below 100 runs before network management, so a network value can replace what it returns. To have the final say, use a priority from 200 to 500. Don't use 999 or higher, because that leaves no room for other plugins to run after yours.

On other hooks, Zero Spam's own callbacks use priority 10, with one exception: the core blocked IP and location check on [`zerospam_access_checks`](#zerospam_access_checks) runs at priority 0.

---

## Filters: IP address and access

### `zerospam_get_ip`

```php
apply_filters( 'zerospam_get_ip', string $ip )
```

**Fires** when Zero Spam finds the visitor's IP address (`User::get_ip()` in `core/class-user.php`). This runs for access checks, logging and detection sharing. If Zero Spam can't find a valid IP address, `get_ip()` returns `false` and the filter doesn't run.

| Parameter | Type | Description |
|---|---|---|
| `$ip` | `string` | The IP address Zero Spam found. |

**Return:** `string`, a valid IPv4 or IPv6 address.

Zero Spam starts from `REMOTE_ADDR`, the only value a visitor can't choose. Since 5.7.14, if `REMOTE_ADDR` isn't a trusted proxy (Cloudflare's ranges, the **Trusted Proxy IPs** setting or [`zerospam_trusted_proxies`](#zerospam_trusted_proxies)), it is the visitor's IP address and no forwarded header is read, so a visitor can't pick their own IP address with an `X-Forwarded-For` header. If it is a trusted proxy, Zero Spam uses the first usable value of `CF-Connecting-IP` (only from Cloudflare addresses), `X-Forwarded-For` (read from the right, skipping trusted proxies), `X-Real-IP` and `True-Client-IP`. Forwarded values must be valid public addresses unless [`zerospam_allow_private_forwarded_ip`](#zerospam_allow_private_forwarded_ip) says otherwise, and `REMOTE_ADDR` is used when none is usable. IPv4-mapped IPv6 addresses (`::ffff:192.0.2.1`) are treated as the IPv4 address they carry. The detection is cached for the request; this filter has the last word and runs on every call. When debug mode is on, the built-in Debug module also uses this filter (at priority 10) to replace the IP address with the **Debug IP** setting.

For a CDN or load balancer, list its addresses under **Trusted Proxy IPs** (*Zero Spam → Settings → Advanced → Trusted proxies*) (or use `zerospam_trusted_proxies`) instead of writing your own logic here. Use this filter for headers Zero Spam doesn't read.

```php
// Use a custom header, but only on requests that come from your own proxy.
add_filter( 'zerospam_get_ip', function ( $ip ) {
	$remote = isset( $_SERVER['REMOTE_ADDR'] ) ? sanitize_text_field( wp_unslash( $_SERVER['REMOTE_ADDR'] ) ) : '';
	if ( '203.0.113.10' === $remote && ! empty( $_SERVER['HTTP_X_MY_CLIENT_IP'] ) ) {
		$visitor = sanitize_text_field( wp_unslash( $_SERVER['HTTP_X_MY_CLIENT_IP'] ) );
		return rest_is_ip_address( $visitor ) ? $visitor : $ip;
	}
	return $ip;
} );
```

### `zerospam_trusted_proxies`

> **Changed in 5.7.14** (filter added in 5.5.8)

```php
apply_filters( 'zerospam_trusted_proxies', array $proxies )
```

**Fires** once per request, when Zero Spam builds its list of trusted proxies (`User::trusted_proxies()` in `core/class-user.php`). The list decides whether Zero Spam reads forwarded headers for the visitor's IP address (see [`zerospam_get_ip`](#zerospam_get_ip)) and whether it trusts the country headers a proxy set (`Utilities::get_proxy_country_code()` in `core/class-utilities.php`).

| Parameter | Type | Description |
|---|---|---|
| `$proxies` | `string[]` | The entries of the **Trusted Proxy IPs** setting. Each is an IP address or a CIDR range, IPv4 or IPv6. |

**Return:** `array` of IP addresses and CIDR ranges.

Add to the array rather than replacing it, so the entries of the setting are kept. Cloudflare's ranges are always trusted and don't need to be added (see [`zerospam_cloudflare_ip_ranges`](#zerospam_cloudflare_ip_ranges)). Invalid entries, and ranges broader than /8 (IPv4) or /32 (IPv6), are ignored. When a request's `REMOTE_ADDR` is in this list, Zero Spam trusts its forwarded IP headers and its `CF-IPCountry` and `X-Forwarded-Country` headers. Before 5.7.14 the filter accepted exact addresses only and applied to the country headers only.

```php
add_filter( 'zerospam_trusted_proxies', function ( $proxies ) {
	$proxies[] = '203.0.113.10';     // Load balancer.
	$proxies[] = '198.51.100.0/24';  // The CDN's address range.
	return $proxies;
} );
```

### `zerospam_allow_private_forwarded_ip`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_allow_private_forwarded_ip', bool $allow )
```

**Fires** when Zero Spam reads the visitor's IP address from a header a trusted proxy forwarded (`User::allow_private_forwarded_ip()` in `core/class-user.php`).

| Parameter | Type | Description |
|---|---|---|
| `$allow` | `bool` | Whether a private or reserved address can be the visitor's IP address. Default: `false`. |

**Return:** `bool`. Return `true` to accept a private or reserved address (10.0.0.0/8, 192.168.0.0/16, fc00::/7, 127.0.0.1 and so on) forwarded by a trusted proxy. Only do this when your visitors really reach the proxy from a private network, such as an intranet. On a public site a private address in a forwarded header is almost always a mistake or a spoof, which is why it is ignored by default.

```php
// Intranet: visitors come through an internal reverse proxy.
add_filter( 'zerospam_allow_private_forwarded_ip', '__return_true' );
```

### `zerospam_shared_ip_warning`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_shared_ip_warning', array|false $verdict )
```

**Fires** when Zero Spam decides whether to warn administrators that many visitors appear to share one IP address, which usually means a CDN or proxy it doesn't know about (`Shared_IP_Warning::get_verdict()` in `core/admin/class-sharedipwarning.php`). Since 6.0 the warning is shown to administrators on Zero Spam's Activity, Rules, Protection, Settings and Help screens, and the Overview lists it under **Needs attention**. The verdict is cached for an hour.

| Parameter | Type | Description |
|---|---|---|
| `$verdict` | `array\|false` | `array( 'ip' => string, 'reason' => 'trusted_proxy'\|'shared_ip' )`, or `false` when there is nothing to warn about. `trusted_proxy` means recent detections were recorded with a trusted proxy's address; `shared_ip` means the latest detections all have the same address. |

**Return:** `array|false`. Return `false` to never show the warning.

```php
// This site is single-user by design; the warning is noise.
add_filter( 'zerospam_shared_ip_warning', '__return_false' );
```

### `zerospam_trust_country_headers`

> **New in 5.7.12**

```php
apply_filters( 'zerospam_trust_country_headers', bool $trust )
```

**Fires** when Zero Spam looks for a country code that a proxy set in the `CF-IPCountry` or `X-Forwarded-Country` header, while finding a visitor's location (`core/class-utilities.php`).

| Parameter | Type | Description |
|---|---|---|
| `$trust` | `bool` | Whether to trust country headers on every request, wherever it came from. Default: `false`. |

**Return:** `bool`. Return `true` only when every request reaches the site through a proxy that overwrites these headers. One example is a server that restores the visitor's IP address, so the proxy's address isn't visible, and refuses direct traffic. Visitors can send any header they like, so with this enabled on an exposed origin, anyone could get around country blocks.

```php
add_filter( 'zerospam_trust_country_headers', '__return_true' );
```

### `zerospam_cloudflare_ip_ranges`

> **New in 5.7.12**

```php
apply_filters( 'zerospam_cloudflare_ip_ranges', array $ranges )
```

**Fires** when Zero Spam checks whether a request came from Cloudflare before it trusts the `CF-Connecting-IP` or `CF-IPCountry` header (`Utilities::cloudflare_ip_ranges()` in `core/class-utilities.php`). Before 5.7.14 only `CF-IPCountry` was checked this way.

| Parameter | Type | Description |
|---|---|---|
| `$ranges` | `string[]` | Cloudflare's published IPv4 and IPv6 ranges in CIDR notation, as shipped with the plugin. |

**Return:** `array` of CIDR ranges or single IP addresses.

```php
add_filter( 'zerospam_cloudflare_ip_ranges', function ( $ranges ) {
	$ranges[] = '198.51.100.0/24'; // A range Cloudflare added after this release.
	return $ranges;
} );
```

### `zerospam_access_checks`

```php
apply_filters( 'zerospam_access_checks', array $access_checks, string $user_ip, array $settings )
```

**Fires** when Zero Spam decides whether to block the current visitor (`Access::get_access()` in `core/class-access.php`). It runs on front-end `template_redirect`, on `login_init` and on XML-RPC calls. It doesn't run for visitors who are logged in, on the IP Allowlist or using rescue mode, or when Zero Spam can't find the visitor's IP address. A block from any check is lifted for an address on the No-lockout addresses list (the administrator addresses saved on activation or update).

| Parameter | Type | Description |
|---|---|---|
| `$access_checks` | `array` | Results of the checks so far, keyed by check name. Starts as an empty array. |
| `$user_ip` | `string` | The visitor's IP address. |
| `$settings` | `array` | All plugin settings, from `Settings::get_settings()`. |

**Return:** `array`. Add one entry per check: `array( 'blocked' => bool, 'type' => string, 'details' => array )`. If any entry has a non-empty `blocked`, Zero Spam blocks the visitor with the **IP Block Handler** setting (the blocked page with a 403, or a redirect). When **Log Blocked IPs** is enabled, it logs each blocking entry as `DB::log( $type, $details )`. If `details['failed']` is empty, it is set to the entry's key.

Zero Spam's own checks use these keys:

| Key | Check | Priority |
|---|---|---|
| `blocked` | Core blocked IP and blocked location check, then (on a network) the network-wide blocks, logged with `failed` = `blocked_network` | 0 |
| `zero_spam` | Enhanced Protection | 10 |
| `stop_forum_spam` | Stop Forum Spam | 10 |
| `project_honeypot` | Project Honeypot | 10 |

Don't use these keys for your own checks.

```php
add_filter( 'zerospam_access_checks', function ( $checks, $user_ip, $settings ) {
	$checks['my_denylist'] = array( 'blocked' => false );
	if ( in_array( $user_ip, array( '198.51.100.7' ), true ) ) {
		$checks['my_denylist'] = array(
			'blocked' => true,
			'type'    => 'blocked',
			'details' => array( 'failed' => 'my_denylist' ),
		);
	}
	return $checks;
}, 10, 3 );
```

### `zero_spam_ip_address_details`

```php
apply_filters( 'zero_spam_ip_address_details', string $ip, array $location_details )
```

**Fires** when Zero Spam looks up the location of an IP address (`Utilities::geolocation()` in `core/class-utilities.php`). It runs after the ipstack lookup and before the IPinfo lookup. Results are cached for one week in the `zerospam_geo_{md5( ip )}` transient, so the filter runs only when the location isn't cached.

| Parameter | Type | Description |
|---|---|---|
| `$ip` | `string` | The IP address being looked up. This is the value being filtered (see the note below). |
| `$location_details` | `array` | Location found so far. Keys: `type`, `hostname`, `timezone`, `organization`, `continent_code`, `continent_name`, `country_code`, `country_name`, `zip`, `region_code`, `region_name`, `city`, `latitude`, `longitude`. A key is `false` when its value is unknown. |

**Return:** `array`, the location details. The value being filtered starts as the IP address string, but Zero Spam uses whatever the filter returns as the location array. The built-in ipbase module is always loaded. It hooks in at priority 10, looks up the IP address and returns the location array. A callback at a priority above 10 therefore receives the location array as its first argument, and that's the safest way to use this filter.

```php
add_filter( 'zero_spam_ip_address_details', function ( $details ) {
	if ( is_array( $details ) && 'GB' === $details['country_code'] && empty( $details['continent_code'] ) ) {
		$details['continent_code'] = 'EU';
	}
	return $details;
}, 20 );
```

---

## Filters: Settings

### `zerospam_settings`

```php
apply_filters( 'zerospam_settings', array $settings )
```

**Fires** when Zero Spam builds its settings registry (`Settings::get_settings()` in `core/class-settings.php`). `Settings::get_settings()` runs it on every call; since 6.0, `Core\Settings_Schema`, which the REST API and the admin read, builds the registry once per request and site. Callbacks can still run many times in one request, so keep them fast.

| Parameter | Type | Description |
|---|---|---|
| `$settings` | `array` | Setting definitions, keyed by setting key. Each definition can hold `title`, `desc`, `section`, `module`, `type`, `options`, `value`, `recommended`, `field_class`, `placeholder` and `suffix`. Since 6.0.0 it may also hold the optional keys below. |

Optional keys since 6.0.0 (without them Zero Spam derives sensible values):

| Key | Meaning |
|---|---|
| `default` | The value when nothing is stored. |
| `secret` | `true` for keys and tokens: write-only over REST, shown masked in the admin, left out of exports. |
| `lockable` | `false` to keep the network administrator from locking it. Every type but `html` is lockable by default. |
| `area`, `group` | Where it appears in the admin, for example `protection` / `integrations`. A section without an area appears under *Protection → Integrations*. |
| `depends_on` | `array( 'key' => …, 'value' => … )`: the setting only applies when another setting has that value, and the admin says so next to it. |
| `order` | Its position among its section's settings. |

A switch that should be on unless turned off sets `'default' => 'enabled'` (its own "on" choice); turning it off then stores `disabled`, so "never set" and "turned off" differ.

**Return:** `array`. Each definition needs a non-empty `type` and `module`. `Settings::is_valid_setting()` skips definitions that lack either one, and logs them when `ZEROSPAM_DEBUG` is on. If `section` is missing, it defaults to `general` (in the 6.0 admin, a setting without a section belongs to its module's section). The 6.0 admin renders every setting from this registry with one generic field renderer and saves it in the `zero-spam-{module}` option through `PATCH zero-spam/v1/settings`, so give a new setting a `module` that matches its section key, give it a plain-language `title` and `desc`, and read its value from that option. See [Priorities](#priorities) to override network values.

```php
// Add a setting to your own section (see zerospam_setting_sections).
add_filter( 'zerospam_settings', function ( $settings ) {
	$options = get_option( 'zero-spam-my_section', array() );
	$settings['my_strict_mode'] = array(
		'title'   => __( 'Strict mode', 'my-plugin' ),
		'section' => 'my_section',
		'module'  => 'my_section',
		'type'    => 'checkbox',
		'options' => array( 'enabled' => false ),
		'value'   => ! empty( $options['my_strict_mode'] ) ? $options['my_strict_mode'] : false,
	);
	return $settings;
} );
```

```php
// Turn off comment protection on staging sites, after network settings are applied.
add_filter( 'zerospam_settings', function ( $settings ) {
	if ( 'staging' === wp_get_environment_type() && isset( $settings['verify_comments'] ) ) {
		$settings['verify_comments']['value'] = false;
	}
	return $settings;
}, 200 );
```

### `zerospam_setting_sections`

```php
apply_filters( 'zerospam_setting_sections', array $sections )
```

**Fires** when Zero Spam builds its list of settings sections (`Settings::get_sections()` in `core/class-settings.php`), which starts from the core `general` and `settings` sections. Since 6.0 the admin reads the sections through `Core\Settings_Schema`: each section becomes a card on *Zero Spam → Protection* (or a group on *Settings*), and the network page lists it too.

| Parameter | Type | Description |
|---|---|---|
| `$sections` | `array` | Sections, keyed by section key. Each section is `array( 'title' => string )` and may also hold `desc` (a description), `order`, and `area` and `group` (where the card appears). The 5.x keys `icon` and `supports` are still accepted but the 6.0 admin doesn't show them for other plugins' sections. |

**Return:** `array` of sections. A section without an `area` appears on *Protection → Integrations*, as a card with its title and its settings.

```php
add_filter( 'zerospam_setting_sections', function ( $sections ) {
	$sections['my_section'] = array(
		'title' => __( 'My Integration', 'my-plugin' ),
	);
	return $sections;
} );
```

---

## Filters: Detection and forms

### `zerospam_preprocess_*`

```php
apply_filters( 'zerospam_preprocess_{form}', array $errors, array $post, string $detection_msg_key )
```

**Fires** when a protected form is submitted, after Zero Spam's built-in checks (honeypot, email and so on) and before it decides whether to reject the submission. Each supported form has its own filter. The built-in David Walsh module uses these filters to check its token.

| Parameter | Type | Description |
|---|---|---|
| `$errors` | `array` | Extra errors as `error_key => message`. Starts as an empty array. |
| `$post` | `array` | The submitted data, sanitized with `Utilities::sanitize_array()`. For Fluent Forms, it's the submitted form data (`$data`). For WooCommerce, it's the sanitized `$_POST`. |
| `$detection_msg_key` | `string` | The setting key for this form's "flagged" message. Pass it to `Utilities::detection_message()` to get the text to show. |

**Return:** `array`. Add `error_key => message` for each failed check. If the array isn't empty, the submission is rejected. Zero Spam removes `zerospam_` from each key and logs the result as the failed reason, so `zerospam_my_check` is logged as `my_check`. To give that reason a readable label in the log, register it with [`zerospam_failed_types`](#zerospam_failed_types). Fluent Forms also returns each message to the form as a field error.

| Filter | Form | Runs during | `$detection_msg_key` | Notes |
|---|---|---|---|---|
| `zerospam_preprocess_comment_submission` | WordPress comments | `preprocess_comment` | `comment_spam_message` | `$post` also gets `comment_author_email`. |
| `zerospam_preprocess_registration_submission` | WordPress registration | `registration_errors` | `registration_spam_message` | Single sites only: a network registers through `wp-signup.php`, which doesn't run it. Since 6.0 `$post` carries the email being registered in `user_email`, and the Stop Forum Spam module uses this filter. |
| `zerospam_preprocess_login_attempt` | WordPress login | `wp_authenticate_user` | `login_spam_message` | |
| `zerospam_preprocess_cf7_submission` | Contact Form 7 | `wpcf7_validate` | `contactform7_spam_message` | |
| `zerospam_preprocess_wpforms_submission` | WPForms | `wpforms_process` | `wpforms_spam_message` | |
| `zerospam_preprocess_fluentform_submission` | Fluent Forms | `fluentform_before_insert_submission` | `fluentforms_spam_message` | `$post` is the Fluent Forms `$data`. |
| `zerospam_preprocess_mailchimp4wp` | Mailchimp for WordPress | `mc4wp_form_errors` | `mailchimp4wp_spam_message` | |
| `zerospam_preprocess_woocommerce_registration` | WooCommerce registration | `woocommerce_register_post` | `woocommerce_registration_spam_message` | Renamed in 5.7.9. |
| `zerospam_preprocess_woocommerce_checkout` | WooCommerce checkout | `woocommerce_checkout_process` | `woocommerce_checkout_spam_message` | Renamed in 5.7.9. |
| `zerospam_preprocess_wp_user_avatar_registration_submission` | ProfilePress registration | `ppress_registration_validation` | `wp_user_avatar_spam_message` | |
| `zerospam_preprocess_gravityforms_submission` | Gravity Forms | `gform_abort_submission_with_confirmation` | `gravityforms_spam_message` | Runs only when David Walsh is enabled. |
| `zerospam_preprocess_formidable_submission` | Formidable Forms | `frm_validate_entry` | `formidable_spam_message` | Runs only when David Walsh is enabled. |
| `zerospam_preprocess_elementor_submission` | Elementor Pro forms | `elementor_pro/forms/validation` | `elementor_flagged_msg` | Registered only when David Walsh is enabled. The Elementor module is loaded only since 5.7.13. Only whether the array is empty matters, and the detection is logged as `david_walsh`. |

Each filter runs only when protection for its form is turned on and the visitor isn't logged in or on the IP Allowlist. The GiveWP module has no preprocess filter.

```php
add_filter( 'zerospam_preprocess_cf7_submission', function ( $errors, $post, $detection_msg_key ) {
	if ( ! empty( $post['your-message'] ) && false !== stripos( $post['your-message'], 'crypto' ) ) {
		$errors['zerospam_crypto_words'] = \ZeroSpam\Core\Utilities::detection_message( $detection_msg_key );
	}
	return $errors;
}, 10, 3 );
```

### `zerospam_excluded_fields`

> **New in 5.7.9**

```php
apply_filters( 'zerospam_excluded_fields', array $excluded )
```

**Fires** when Zero Spam gets the list of submitted fields to skip while checking forms for blocked email domains and disallowed words (`Utilities::get_excluded_fields()` in `core/class-utilities.php`). Contact Form 7, WPForms, Fluent Forms, Gravity Forms and Formidable Forms use this list through `Utilities::check_fields_for_spam()`.

| Parameter | Type | Description |
|---|---|---|
| `$excluded` | `string[]` | Field names to skip. By default this covers CAPTCHA tokens (Cloudflare Turnstile, reCAPTCHA, hCaptcha), nonces, internal fields of the supported form plugins, Zero Spam's own David Walsh key and the honeypot field. |

**Return:** `array` of field names.

```php
add_filter( 'zerospam_excluded_fields', function ( $excluded ) {
	$excluded[] = 'frc-captcha-solution'; // Friendly Captcha token.
	return $excluded;
} );
```

### `zerospam_davidwalsh_selectors`

> Since 5.6.0

```php
apply_filters( 'zerospam_davidwalsh_selectors', array $selectors )
```

**Fires** when the David Walsh module builds the list of CSS selectors for forms that its script should protect (`modules/davidwalsh/class-davidwalsh.php`). The list then goes to the front-end script.

| Parameter | Type | Description |
|---|---|---|
| `$selectors` | `string[]` | Selectors for the supported form plugins, plus any from the **Custom Form Selectors** setting. |

**Return:** `array` of CSS selectors.

```php
add_filter( 'zerospam_davidwalsh_selectors', function ( $selectors ) {
	$selectors[] = '.my-custom-signup-form';
	return $selectors;
} );
```

### `zerospam_detection_message`

```php
apply_filters( 'zerospam_detection_message', string $message, string|false $setting_msg_key )
```

**Fires** when Zero Spam gets the message to show a visitor whose submission it blocked (`Utilities::detection_message()` in `core/class-utilities.php`). Every form module uses it.

| Parameter | Type | Description |
|---|---|---|
| `$message` | `string` | The message. It comes from the setting `$setting_msg_key` when that setting has a value. Otherwise it's the default "You have been flagged as spam/malicious user." |
| `$setting_msg_key` | `string\|false` | The setting key for the message, for example `comment_spam_message`, or `false`. |

**Return:** `string`, the message.

```php
add_filter( 'zerospam_detection_message', function ( $message, $setting_msg_key ) {
	if ( 'login_spam_message' === $setting_msg_key ) {
		$message .= ' ' . __( 'Contact support@example.com if this is a mistake.', 'my-plugin' );
	}
	return $message;
}, 10, 2 );
```

### `zerospam_detection_title`

```php
apply_filters( 'zerospam_detection_title', string $title, string|false $setting_msg_key )
```

**Fires** when `Utilities::detection_title()` (`core/class-utilities.php`) is called for the page title of a blocked submission.

> **Not applied by Zero Spam since 6.0.0.** Up to 5.7.14 the comments module called `detection_title()` for the page shown when a comment is blocked. In 6.0 that page is rendered by `Front\Block_Page` with its own title, and nothing in Zero Spam calls `detection_title()`, so this filter only runs if your own code calls that method. To change the blocked comment page, use [`zerospam_block_page_template`](#zerospam_block_page_template) with the `comment-blocked` template.

| Parameter | Type | Description |
|---|---|---|
| `$title` | `string` | The title. Default: "Blocked for Suspected Malicious IP/Spam". |
| `$setting_msg_key` | `string\|false` | The setting key for the related message, for example `comment_spam_message`. |

**Return:** `string`, the title.

```php
add_filter( 'zerospam_detection_title', function ( $title, $setting_msg_key ) {
	return __( 'Comment not accepted', 'my-plugin' );
}, 10, 2 );
```

### `zerospam_types`

```php
apply_filters( 'zerospam_types', array $types )
```

**Fires** when Zero Spam needs the labels of its detection (log) types (`Stats_Controller::type_labels()` in `includes/rest/class-statscontroller.php`), at most once per request. The labels appear on *Zero Spam → Activity* (the log, its type filter, the details drawer and Reports), in the `activity` and `stats` REST answers and on the network page's statistics.

| Parameter | Type | Description |
|---|---|---|
| `$types` | `array` | Detection types, keyed by type. Each is `array( 'label' => string, 'color' => string )`. `color` was used by the 5.x chart and is ignored since 6.0. Built-in types include `blocked`, `comment`, `registration`, `login`, `contactform7`, `wpforms`, `gravityforms`, `formidable`, `fluent_form`, `mailchimp4wp`, `woocommerce_registration`, `woocommerce_checkout`, `wp_user_avatar`, `givewp` and `elementor`. |

**Return:** `array` of types. Only `label` is read (HTML is stripped). If a type has no label, its raw key is shown.

```php
add_filter( 'zerospam_types', function ( $types ) {
	$types['my_form'] = array(
		'label' => __( 'My Form', 'my-plugin' ),
		'color' => '#2271b1',
	);
	return $types;
} );
```

### `zerospam_failed_types`

```php
apply_filters( 'zerospam_failed_types', array $types )
```

**Fires** when Zero Spam labels the reason a detection failed (`Activity_Controller::failed_label()` in `includes/rest/class-activitycontroller.php`), at most once per request. The labels appear in the details of a detection on *Zero Spam → Activity* and in the `activity` REST answers.

| Parameter | Type | Description |
|---|---|---|
| `$types` | `array` | Labels for failed reasons, as `failed_key => label` (a string). Core adds `honeypot`, `blocked_email_domain`, `blocked` and `blocked_network`. The David Walsh, Enhanced Protection and Stop Forum Spam modules add their own. |

**Return:** `array`. HTML is stripped from labels. If a failed reason has no label, its key is shown with underscores and hyphens turned into spaces and the first letter capitalised.

```php
add_filter( 'zerospam_failed_types', function ( $types ) {
	$types['crypto_words'] = __( 'Crypto spam words', 'my-plugin' );
	return $types;
} );
```

---

## Filters: Login

### `zerospam_login_skip_check`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_login_skip_check', bool $skip, array $post, WP_User|WP_Error $user )
```

**Fires** while Zero Spam checks a login, on `wp_authenticate_user`, before it looks at the honeypot or the David Walsh key (`Login::process_form()` in `modules/login/class-login.php`).

| Parameter | Type | Description |
|---|---|---|
| `$skip` | `bool` | `true` when Zero Spam detected a later step of a login whose password step already succeeded, such as a two-factor code. Otherwise `false`. |
| `$post` | `array` | The sanitized `$_POST` data. |
| `$user` | `WP_User\|WP_Error` | The user being authenticated, or the error from an earlier callback. |

**Return:** `bool`. Return `true` to skip the login honeypot and David Walsh checks, for example for your own login flow (SSO, a custom login endpoint or a multi-step login). Return `false` to force the checks on a request Zero Spam detected as a later step. IP block checks aren't affected. Every skip fires [`zerospam_login_checks_waived`](#zerospam_login_checks_waived).

```php
// Don't check logins that come from our single sign-on handler.
add_filter( 'zerospam_login_skip_check', function ( $skip, $post, $user ) {
	if ( isset( $post['my_sso_token'] ) && ! is_wp_error( $user ) ) {
		return true;
	}
	return $skip;
}, 10, 3 );
```

### `zerospam_login_intent_ttl`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_login_intent_ttl', int $ttl )
```

**Fires** when Zero Spam works out how long a login intent token stays valid (`Login::get_intent_ttl()` in `modules/login/class-login.php`). The token is set when the login page loads or a password step succeeds, and lets a login go through when the page's David Walsh key expired or was used up (a cached login page, the back button), as long as nothing in the request looks like spam.

| Parameter | Type | Description |
|---|---|---|
| `$ttl` | `int` | Lifetime in seconds. Default: `600` (10 minutes). |

**Return:** `int`. The value is clamped to between 60 and 3600 seconds, and a token never lives longer than one hour in total, however often it is renewed.

```php
// Give people 30 minutes to finish a slow two-step login.
add_filter( 'zerospam_login_intent_ttl', function () {
	return 30 * MINUTE_IN_SECONDS;
} );
```

---

## Filters: Blocked page, lockout rescue and .htaccess

### `zerospam_block_page_template`

> **Since 6.0.0**

```php
apply_filters( 'zerospam_block_page_template', string $path, string $template, array $args )
```

**Fires** when Zero Spam renders one of the pages a visitor sees when blocked (`Block_Page::template()` in `core/front/class-blockpage.php`).

| Parameter | Type | Description |
|---|---|---|
| `$path` | `string` | Full path of the PHP file that renders the page's copy. Default: the file of the same name in `includes/templates/front/`. |
| `$template` | `string` | Which page: `blocked`, `rescue-sent`, `rescue-confirm`, `rescue-expired`, `form-error` or `comment-blocked`. |
| `$args` | `array` | The page's arguments, available to the file as `$args`. Each default template lists its own at the top (for `blocked`: `heading`, `subheading`, `message`, `details`, `rescue`). |

**Return:** `string`, a full file path. Only an existing, readable `.php` file is used (the path is resolved with `realpath()`); anything else falls back to the default template. The file renders the page's copy only: the document around it (language, styles, the mark and the wall) stays Zero Spam's, and the page has no JavaScript. Your file must escape everything it prints. Start from a copy of the default template so the rescue form keeps working.

```php
// Use the theme's own copy of the blocked page.
add_filter( 'zerospam_block_page_template', function ( $path, $template ) {
	$custom = get_stylesheet_directory() . '/zero-spam/' . $template . '.php';
	return file_exists( $custom ) ? $custom : $path;
}, 10, 2 );
```

### `zerospam_rescue_form_enabled`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_rescue_form_enabled', bool $enabled )
```

**Fires** when Zero Spam decides whether the blocked page offers the "Help for site owners" rescue form, which emails an administrator a one-time rescue link (`Rescue_Link::form_enabled()` in `core/class-rescuelink.php`).

| Parameter | Type | Description |
|---|---|---|
| `$enabled` | `bool` | Whether to offer the form. Default: `true`. |

**Return:** `bool`. Return `false` to hide the form. Submissions then send nothing, so the rescue key and the other ways back in are the only options for a blocked administrator.

```php
add_filter( 'zerospam_rescue_form_enabled', '__return_false' );
```

### `zerospam_rescue_email_via_cron`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_rescue_email_via_cron', bool $use_cron )
```

**Fires** when a rescue email is queued (`Rescue_Link::schedule()` in `core/class-rescuelink.php`).

| Parameter | Type | Description |
|---|---|---|
| `$use_cron` | `bool` | `true` to send the email from a WP-Cron event, `false` to send it on `shutdown` at the end of the request. Default: `true`, unless `DISABLE_WP_CRON` is `true`. |

**Return:** `bool`. Sending from WP-Cron keeps the blocked visitor's request fast. The link is created when the event runs, so its 15 minutes start then. A site that disables WP-Cron but runs `wp-cron.php` from a system cron can return `true` to keep sending from cron.

```php
// WP-Cron is disabled in wp-config.php but a system cron runs wp-cron.php every minute.
add_filter( 'zerospam_rescue_email_via_cron', '__return_true' );
```

### `zerospam_admin_safe_ip_enabled`

> **Since 5.7.14**

```php
apply_filters( 'zerospam_admin_safe_ip_enabled', bool $enabled, string $ip )
```

**Fires** when an administrator activates or updates Zero Spam, just before their IP address is saved as one Zero Spam never locks out (`Admin_Safe_IPs::protect_current_admin()` in `core/class-adminsafeips.php`). Only public addresses of administrators who reach the site directly or through a trusted proxy get this far. Visitors from a saved address are still checked for spam.

| Parameter | Type | Description |
|---|---|---|
| `$enabled` | `bool` | Whether to save the address. Default: `true`. |
| `$ip` | `string` | The administrator's IP address. |

**Return:** `bool`. Return `false` to stop saving the address, for example on managed sites where administrators work from shared office or VPN addresses you don't want to exempt.

```php
add_filter( 'zerospam_admin_safe_ip_enabled', function ( $enabled, $ip ) {
	// Never exempt the shared office network.
	return \ZeroSpam\Core\Utilities::ip_in_range( $ip, '198.51.100.0/24' ) ? false : $enabled;
}, 10, 2 );
```

### `zerospam_htaccess_file`

> **Since 5.7.14.** Intended for tests.

```php
apply_filters( 'zerospam_htaccess_file', string $htaccess_file )
```

**Fires** when Zero Spam writes its deny rules for blocked IP addresses to `.htaccess`, if the **IP Block Method** setting is one of the `.htaccess` options (`Utilities::refresh_htaccess()` in `core/class-utilities.php`).

| Parameter | Type | Description |
|---|---|---|
| `$htaccess_file` | `string` | Full path of the file. Default: `.htaccess` in the WordPress home directory (`get_home_path()`). |

**Return:** `string`, a full file path. This filter exists so automated tests can write the rules to a temporary file instead of the real one. Don't use it on a live site: Apache only reads the `.htaccess` file in the site's directory, so rules written anywhere else do nothing.

```php
// In a test: write the rules to a scratch file.
add_filter( 'zerospam_htaccess_file', function () {
	return sys_get_temp_dir() . '/zerospam-test.htaccess';
} );
```

---

## Filters: Admin screens

### `zerospam_dashboard_widget_visible`

> **New in 5.7.9**

```php
apply_filters( 'zerospam_dashboard_widget_visible', bool|null $has_access )
```

**Fires** when the Zero Spam dashboard widget checks whether the current user may see it (`Dashboard_Widget::has_widget_access()` in `core/admin/class-dashboardwidget.php`), once per request.

| Parameter | Type | Description |
|---|---|---|
| `$has_access` | `bool\|null` | `null` uses the built-in check: the **Dashboard widget** switch, then the role visibility setting, with super admins always allowed. |

**Return:** `null` to keep the built-in check, or `bool` to decide yourself and skip the role check. The widget class is loaded only when the **Dashboard widget** setting is on, so returning `true` can't show the widget while that setting is off.

```php
add_filter( 'zerospam_dashboard_widget_visible', function ( $has_access ) {
	return current_user_can( 'edit_others_posts' ) ? true : $has_access;
} );
```

### `zerospam_documentation_sections`

> Since 5.7.0. **Changed in 6.0.0:** the guides appear on *Zero Spam → Help*.

```php
apply_filters( 'zerospam_documentation_sections', array $sections )
```

**Fires** when Zero Spam builds the guides of *Zero Spam → Help* (`Documentation::sections()` in `core/admin/class-documentation.php`). The Help screen loads them from the internal `zero-spam/v1/ui/help/docs` route.

| Parameter | Type | Description |
|---|---|---|
| `$sections` | `array` | Guides, keyed by ID. Each is `array( 'title' => string, 'template' => string, 'priority' => int )`. `template` is the absolute path of a PHP file to include. Built-in guides: `rest-api` (10), `api-monitoring` (20), `network-statistics` (30, multisite only), `lockout-rescue` (40), `developer-hooks` (50), `network-settings` (60, multisite only). |

**Return:** `array`. Guides are sorted by `priority` (default 10); entries without a title or a readable template are dropped. The template's output is reshaped for the Help screen (its headings move below the screen's own, and an accordion block becomes a disclosure) and always passed through `wp_kses_post()`, so scripts and any other markup it doesn't allow are removed.

```php
add_filter( 'zerospam_documentation_sections', function ( $sections ) {
	$sections['my-feature'] = array(
		'title'    => __( 'My Feature', 'my-plugin' ),
		'template' => plugin_dir_path( __FILE__ ) . 'docs/my-feature.php',
		'priority' => 70,
	);
	return $sections;
} );
```

### `zerospam_news_feed_enabled`

> **Since 6.0.0**

```php
apply_filters( 'zerospam_news_feed_enabled', bool $enabled )
```

**Fires** when Zero Spam decides whether to download and show articles and security notices from zerospam.org on its admin screens (`News_Feed::is_enabled()` in `includes/class-newsfeed.php`).

| Parameter | Type | Description |
|---|---|---|
| `$enabled` | `bool` | Whether the **Zero Spam News** setting (*Settings → General*) is on. It is on by default. |

**Return:** `bool`. Return `false` to turn the news off whatever the setting says; nothing is downloaded from zerospam.org then.

```php
// Managed hosting: no news feed on client sites.
add_filter( 'zerospam_news_feed_enabled', '__return_false' );
```

---

## Filters: REST API

These filters apply to the `zero-spam/v1/settings` route (`includes/rest/class-settingscontroller.php`). They were added in 5.7.0.

### `zero_spam_rest_settings_read_capability`

```php
apply_filters( 'zero_spam_rest_settings_read_capability', string $capability, string $scope )
```

**Fires** when a `GET zero-spam/v1/settings` request is checked for permission.

| Parameter | Type | Description |
|---|---|---|
| `$capability` | `string` | The capability required. `manage_network_options` for the `network` scope, otherwise `manage_options`. |
| `$scope` | `string` | The request's `scope` parameter: `site`, `network` or `resolved` (the default). |

**Return:** `string`, a capability name.

```php
add_filter( 'zero_spam_rest_settings_read_capability', function ( $capability, $scope ) {
	return 'network' === $scope ? $capability : 'edit_others_posts';
}, 10, 2 );
```

### `zero_spam_rest_settings_update_capability`

```php
apply_filters( 'zero_spam_rest_settings_update_capability', string $capability, string $scope )
```

**Fires** when a request to update `zero-spam/v1/settings` is checked for permission.

| Parameter | Type | Description |
|---|---|---|
| `$capability` | `string` | The capability required. `manage_network_options` for `network`, otherwise `manage_options`. |
| `$scope` | `string` | `site` (the default) or `network`. |

**Return:** `string`, a capability name.

```php
add_filter( 'zero_spam_rest_settings_update_capability', function ( $capability, $scope ) {
	return 'site' === $scope ? 'manage_zero_spam' : $capability; // A custom capability.
}, 10, 2 );
```

### `zero_spam_rest_settings_whitelist`

```php
apply_filters( 'zero_spam_rest_settings_whitelist', array $whitelist )
```

> **Changed in 6.0.0**

**Fires** when the REST settings controller registers the route's arguments (with the two original entries only) and, since 6.0.0, once per request and site when a request is handled, with every setting of the registry that holds a value (`includes/rest/class-settingscontroller.php`).

| Parameter | Type | Description |
|---|---|---|
| `$whitelist` | `array` | The settings the route accepts, keyed by setting key. The original entries `zerospam` and `zerospam_confidence_min` carry a schema (`type`, `enum`, `minimum`, `maximum`, `sanitize_callback`, `validate_callback`, `default`, `description`). Since 6.0.0 every other registry setting is added with `type`, `description`, `default` and `module`, and is checked against the settings registry. |

**Return:** `array`. Remove a key to keep that setting out of the REST API. An entry you add is sanitized, then validated, with its own `sanitize_callback` and `validate_callback`, and stored in the `zero-spam-{module}` option of its `module` (`zero-spam-zerospam` when it has none); with `scope=network` it is stored in the network settings (`zerospam_network_settings`). A setting you register with [`zerospam_settings`](#zerospam_settings) is accepted without this filter.

```php
add_filter( 'zero_spam_rest_settings_whitelist', function ( $whitelist ) {
	$whitelist['zerospam_timeout'] = array(
		'type'              => 'integer',
		'sanitize_callback' => 'absint',
		'default'           => 5,
		'description'       => __( 'API timeout in seconds', 'my-plugin' ),
	);
	return $whitelist;
} );
```

---

## Filters: Logging

### `zerospam_log_record`

```php
apply_filters( 'zerospam_log_record', array $record )
```

**Fires** just before a detection is saved to the `{prefix}wpzerospam_log` table (`DB::log()` in `includes/class-db.php`).

| Parameter | Type | Description |
|---|---|---|
| `$record` | `array` | The row to insert. Keys: `user_ip`, `log_type`, `date_recorded`, `page_url`, `submission_data` (JSON). The built-in ipbase and IPinfo modules add `country`, `country_name`, `region`, `region_name`, `city`, `zip`, `latitude` and `longitude`. |

**Return:** `array`. Each key must be a column of the log table, because the array is passed straight to `$wpdb->insert()`.

```php
// Don't store the full page URL with its query string.
add_filter( 'zerospam_log_record', function ( $record ) {
	$record['page_url'] = strtok( $record['page_url'], '?' );
	return $record;
} );
```

---

## Filters: Other

### `zerospam_countries`

```php
apply_filters( 'zerospam_countries', array $countries )
```

**Fires** when Zero Spam builds its country list (`Utilities::countries()` in `core/class-utilities.php`). The list is used for location blocking and country labels.

| Parameter | Type | Description |
|---|---|---|
| `$countries` | `array` | `ISO 3166-1 alpha-2 code => English name`. |

**Return:** `array`.

```php
add_filter( 'zerospam_countries', function ( $countries ) {
	$countries['XK'] = __( 'Kosovo', 'my-plugin' );
	return $countries;
} );
```

---

## Actions: Detections

### `zero_spam_flagged_attempt`

> Since 5.4.5

```php
do_action( 'zero_spam_flagged_attempt', string $module, string $signal, array $data )
```

**Fires** when a module reports a flagged submission through Zero Spam's shared logging and sharing path. In 6.0.0, only the Elementor Pro module (`modules/elementor/class-elementor.php`) fires it for blocked email domains, disallowed words and missing or invalid David Walsh tokens.

| Parameter | Type | Description |
|---|---|---|
| `$module` | `string` | The module key, which is also the log type, for example `elementor`. |
| `$signal` | `string` | The check that failed, for example `blocked_email_domain`, `disallowed_list` or `david_walsh`. |
| `$data` | `array` | Details of the submission, such as the form name and field. |

Zero Spam's own callback (`Plugin::flagged_attempt()`, priority 10) logs the detection when the `{module}_log_flagged_attempts` setting is `enabled`. When **Usage Data Sharing** is on, it also fires [`zerospam_share_detection`](#zerospam_share_detection). Your own integration can fire this action to use the same path.

```php
add_action( 'zero_spam_flagged_attempt', function ( $module, $signal, $data ) {
	if ( 'elementor' === $module ) {
		error_log( sprintf( 'Zero Spam flagged an Elementor form: %s', $signal ) );
	}
}, 10, 3 );
```

### `zero_spam_detection`

> Since 5.4.5

```php
do_action( 'zero_spam_detection', array $details, array $validation_errors )
```

**Fires** once for each Gravity Forms submission that Zero Spam rejects, before it logs or shares anything (`modules/gravityforms/class-gravityforms.php`). It fires whether or not logging and sharing are enabled. No other module fires this action.

| Parameter | Type | Description |
|---|---|---|
| `$details` | `array` | The sanitized submitted data plus `type` (`gravityforms`). |
| `$validation_errors` | `string[]` | The failed checks, for example `honeypot`, `blocked_email_domain`, `disallowed_list`, `david_walsh`. |

```php
add_action( 'zero_spam_detection', function ( $details, $validation_errors ) {
	do_action( 'my_plugin_count_spam', 'gravityforms', count( $validation_errors ) );
}, 10, 2 );
```

### `zerospam_share_detection`

```php
do_action( 'zerospam_share_detection', array $details )
```

**Fires** when **Usage Data Sharing** (`share_data`) is enabled and a detection should be reported to zerospam.org. Every form module fires it (`modules/*/`, `modules/class-stopforumspam.php`, `includes/class-plugin.php`), once for each failed check.

| Parameter | Type | Description |
|---|---|---|
| `$details` | `array` | Details of the detection. It always includes `type` (the detection type) and usually `failed` (the failed check). The other keys depend on the module, for example the submitted fields, `comment_author_email` or `user_email`. |

The Enhanced Protection module (`modules/class-zerospam.php`) listens at priority 10. It keeps only the type, failed reason, IP address, email and names, adds them to a capped queue, and sends the queue later from the `zerospam_async_share_detection` cron event.

```php
add_action( 'zerospam_share_detection', function ( $details ) {
	if ( ! empty( $details['failed'] ) && 'honeypot' === $details['failed'] ) {
		do_action( 'my_plugin_honeypot_hit', $details['type'] );
	}
} );
```

---

## Actions: Login

### `zerospam_login_checks_waived`

> **Since 5.7.14**

```php
do_action( 'zerospam_login_checks_waived', string $reason, WP_User|WP_Error $user, array $post )
```

**Fires** when Zero Spam let a login through without the honeypot and David Walsh checks (`Login::checks_waived()` in `modules/login/class-login.php`). Waived logins aren't written to the detection log, which only records blocked attempts. With `WP_DEBUG` on, the reason (and nothing else) goes to Zero Spam's debug log.

| Parameter | Type | Description |
|---|---|---|
| `$reason` | `string` | `second_step` (a later step of a login whose password step succeeded), `skipped_by_filter` ([`zerospam_login_skip_check`](#zerospam_login_skip_check) returned `true`) or `bypassed_by_intent` (the page's fields were missing or had lapsed, and the visitor had a valid login intent token). |
| `$user` | `WP_User\|WP_Error` | The user being authenticated, or the error from an earlier callback. |
| `$post` | `array` | The sanitized `$_POST` data. |

```php
add_action( 'zerospam_login_checks_waived', function ( $reason, $user, $post ) {
	if ( 'skipped_by_filter' === $reason ) {
		error_log( 'Zero Spam skipped a login check for our custom flow.' );
	}
}, 10, 3 );
```

---

## Actions: Network settings (multisite)

> Since 5.7.0

These actions fire inside `Network_Settings::resolve_all_settings()` (`includes/class-networksettings.php`), which is hooked to [`zerospam_settings`](#zerospam_settings) at priority 100. They fire only on multisite, and only for settings the network administrator has configured. Settings are resolved every time they're read, so these actions can fire many times in one request. Keep callbacks light, and remove repeats yourself if you write to a log.

### `zerospam_network_setting_enforced`

```php
do_action( 'zerospam_network_setting_enforced', string $setting_key, mixed $network_value, mixed $original_value, array $network_config )
```

**Fires** when the network administrator has locked a setting and the network value replaces the site's value.

| Parameter | Type | Description |
|---|---|---|
| `$setting_key` | `string` | The setting key. |
| `$network_value` | `mixed` | The value the network enforces. |
| `$original_value` | `mixed` | The value before the network value was applied. |
| `$network_config` | `array` | The network entry for this setting: `value`, `locked`, `updated_by`, `updated_at`. |

```php
add_action( 'zerospam_network_setting_enforced', function ( $setting_key, $network_value, $original_value, $network_config ) {
	if ( $original_value !== $network_value ) {
		error_log( sprintf( 'Site %d: %s locked to %s', get_current_blog_id(), $setting_key, wp_json_encode( $network_value ) ) );
	}
}, 10, 4 );
```

### `zerospam_network_setting_overridden`

```php
do_action( 'zerospam_network_setting_overridden', string $setting_key, mixed $site_value, mixed $network_value, int $site_id )
```

**Fires** when a site has its own value for a setting that isn't locked, so the site's value wins over the network default. It doesn't fire in the network admin.

| Parameter | Type | Description |
|---|---|---|
| `$setting_key` | `string` | The setting key. |
| `$site_value` | `mixed` | The site's own value. |
| `$network_value` | `mixed` | The network default it overrides. |
| `$site_id` | `int` | The current site (blog) ID. |

```php
add_action( 'zerospam_network_setting_overridden', function ( $setting_key, $site_value, $network_value, $site_id ) {
	if ( 'verify_comments' === $setting_key && 'enabled' !== $site_value ) {
		error_log( "Site {$site_id} turned off comment protection." );
	}
}, 10, 4 );
```

### `zerospam_network_setting_default`

```php
do_action( 'zerospam_network_setting_default', string $setting_key, mixed $network_value, mixed $original_value )
```

**Fires** when a site has no value of its own for a setting that isn't locked, so the network default applies.

| Parameter | Type | Description |
|---|---|---|
| `$setting_key` | `string` | The setting key. |
| `$network_value` | `mixed` | The network default that applies. |
| `$original_value` | `mixed` | The value before the network default was applied, usually the plugin default. |

```php
add_action( 'zerospam_network_setting_default', function ( $setting_key, $network_value ) {
	// Example: count how many settings follow the network.
	$GLOBALS['my_zerospam_defaults'][ $setting_key ] = $network_value;
}, 10, 2 );
```

### `zerospam_network_settings_applied`

```php
do_action( 'zerospam_network_settings_applied', array $settings, array $network_settings )
```

**Fires** after network values have been applied to all settings. It doesn't fire on single sites, or when the network hasn't configured any settings.

| Parameter | Type | Description |
|---|---|---|
| `$settings` | `array` | The final setting definitions after network values were applied. |
| `$network_settings` | `array` | The full network configuration, `array( 'settings' => array( key => network_config ) )`. |

```php
add_action( 'zerospam_network_settings_applied', function ( $settings, $network_settings ) {
	foreach ( $network_settings['settings'] as $key => $config ) {
		if ( ! empty( $config['locked'] ) && ( $settings[ $key ]['value'] ?? null ) !== $config['value'] ) {
			error_log( "Zero Spam: locked setting {$key} was changed after network resolution." );
		}
	}
}, 10, 2 );
```

---

## Actions: Updates

### `zerospam_plugin_updated`

> **New in 5.7.9**

```php
do_action( 'zerospam_plugin_updated', string $version )
```

**Fires** on `init` after Zero Spam has run one or more pending one-time data migrations, which usually happens on the first request after an update (`Migrations::run()` in `includes/class-migrations.php`). It doesn't fire on requests where there was nothing to migrate. Zero Spam fires no hooks of its own during activation or uninstall.

| Parameter | Type | Description |
|---|---|---|
| `$version` | `string` | The installed plugin version (`ZEROSPAM_VERSION`). |

```php
add_action( 'zerospam_plugin_updated', function ( $version ) {
	delete_transient( 'my_plugin_zerospam_cache' );
} );
```

---

## Actions: Form scripts

### `zerospam_*_scripts`

```php
do_action( 'zerospam_{form}_scripts' )
```

**Fires** when a supported form plugin loads its front-end assets. The David Walsh module listens and enqueues its `zerospam-davidwalsh` script. These actions take no parameters.

| Action | Fires during | File |
|---|---|---|
| `zerospam_fluentforms_scripts` | `fluentform_load_form_assets` | `modules/fluentforms/class-fluentforms.php` |
| `zerospam_mailchimp4wp_scripts` | `mc4wp_load_form_scripts` | `modules/mailchimpforwp/class-mailchimpforwp.php` |
| `zerospam_gravityforms_scripts` | `gform_enqueue_scripts` (when David Walsh is enabled) | `modules/gravityforms/class-gravityforms.php` |
| `zerospam_formidable_scripts` | `frm_enqueue_form_scripts` (when David Walsh is enabled) | `modules/formidable/class-formidable.php` |
| `zerospam_elementor_scripts` | `elementor/frontend/after_enqueue_scripts` (when David Walsh is enabled; loaded since 5.7.13) | `modules/elementor/class-elementor.php` |

```php
add_action( 'zerospam_gravityforms_scripts', function () {
	wp_enqueue_script( 'my-gf-spam-helper', plugins_url( 'js/gf-helper.js', __FILE__ ), array(), '1.0.0', true );
} );
```

---

## Deprecated hooks

> **Deprecated in 6.0.0, removed in 7.0.0.**

These hooks were fired only by the 5.x admin screens. Those screens were removed in 6.0.0 (the new admin renders settings from the settings registry in the browser), so **nothing fires these hooks any more**: there is no settings page, field, map or promo notice for a callback to act on. When a plugin still hooks one, Zero Spam raises the same notice `_deprecated_hook()` gives, once per request in the admin (visible with `WP_DEBUG`), from `Core\Deprecated_Hooks` (`core/class-deprecatedhooks.php`). Remove these callbacks; they are taken off this page in 7.0.

| Hook | Type | What it did in 5.x | Use instead |
|---|---|---|---|
| `zerospam_settings_page_top` | action | Printed at the top of each 5.x settings view. | Nothing. Describe your settings with `title` and `desc` in [`zerospam_settings`](#zerospam_settings), or add a guide with [`zerospam_documentation_sections`](#zerospam_documentation_sections). |
| `zerospam_setting_field_before` | action | Printed before a setting's control (the network lock badge). | Nothing. The 6.0 admin shows network locks itself. |
| `zerospam_setting_field_after` | action | Printed after a setting's control (network default or override). | Nothing. The 6.0 admin shows where each value comes from. |
| `zerospam_setting_field_disabled` | filter | Disabled a setting's control. | [`zerospam_settings`](#zerospam_settings). Network locks are applied for you; to force a value, set it there at a priority of 200 or more. |
| `zerospam_google_map` | action | Printed a Google Maps embed in the log entry details. | Nothing. The 6.0 details link to Google Maps, and the Google Maps API key setting was removed. |
| `zerospam_display_promo_notice` | filter | Decided whether to show the Enhanced Protection promo notice. | Nothing. The notice was removed in 6.0.0. |
| `zerospam_promo_notice_displayed` | action | The promo notice was shown. | Nothing. |
| `zerospam_promo_notice_dismissed` | action | The promo notice was dismissed. | Nothing. |
| `zerospam_promo_notice_clicked` | action | A link in the promo notice was clicked. | Nothing. |

---

## Deprecated AJAX actions and form handlers

> **Deprecated in 6.0.0, removed in 6.1.0.**

The 5.x screens' AJAX actions and form handlers are kept for one release as shims (`Includes\Legacy_Endpoints` in `includes/class-legacyendpoints.php`). Each checks the capability and nonce the 5.x handler checked, raises a deprecation notice (visible with `WP_DEBUG`) and does its work through the REST route that replaced it, so that route's permission check and validation apply. AJAX answers keep the 5.x shape (`wp_send_json_success()` / `wp_send_json_error()` with a `message`), with the route's data as the payload; form handlers redirect to the 6.0 page that replaced their screen. Move to the REST routes (see [REST API](REST-API)) before 6.1.

**AJAX actions** (`wp_ajax_{action}`, network administrators, multisite only):

| Action | Replaced by |
|---|---|
| `zerospam_network_set_setting` | `PATCH zero-spam/v1/settings?scope=network`, then `POST network-settings/{key}/lock` when `locked` is 1 |
| `zerospam_network_lock_setting` | `POST network-settings/{key}/lock` |
| `zerospam_network_unlock_setting` | `POST network-settings/{key}/unlock` |
| `zerospam_network_apply_all` | `POST network-settings/apply-all` |
| `zerospam_network_reset_site` | `POST network-settings/site/{id}/reset` |
| `zerospam_network_get_comparison` | `GET network/comparison` (its first page of 20 sites) |
| `zerospam_network_export` | `GET network-settings/export` (without keys and webhook addresses) |
| `zerospam_network_import` | `POST network-settings/import` |
| `zerospam_network_apply_template` | `POST network-settings/templates/{slug}/apply` |
| `zerospam_network_save_template` | `POST network-settings/templates` |
| `zerospam_network_delete_template` | `DELETE network-settings/templates/{slug}` |
| `zerospam_network_save_notification_settings` | `PUT network/notifications` |
| `zerospam_network_toggle_notifications` | `PUT network/notifications` |
| `zerospam_export_network_stats` | `GET network/stats` (up to 100 sites) |

**Form handlers** (site administrators):

| Handler | Replaced by |
|---|---|
| `admin_action_add_blocked_ip` (`admin.php?action=add_blocked_ip`) | `POST zero-spam/v1/rules/blocks` |
| `admin_action_import_settings` (`admin.php?action=import_settings`) | `POST zero-spam/v1/settings/import` |
| `admin_post_zerospam_refresh_htaccess` | `POST zero-spam/v1/settings/actions/refresh-htaccess` |
| `admin_post_zerospam_remove_admin_safe_ip` | `DELETE zero-spam/v1/rules/no-lockout/{ip}` |

Also deprecated:

- The `zerospam-action` links of the 5.x settings screen (`autoconfigure`, `dismiss-settings-review-notice`, `dismiss-api-monitoring-notice`) still work, with their nonce checked, and are removed in 6.1.0.
- The dashboard widget's `zerospam_refresh_dashboard` AJAX action stays registered but raises `_doing_it_wrong()` once per request; use `GET zero-spam/v1/stats/timeseries`.
- The Enhanced Protection promo's two AJAX actions (`zerospam_dismiss_promo_notice`, `zerospam_track_promo_click`) were removed with the promo.

---

## Scheduled events

Zero Spam also schedules these WP-Cron events. WP-Cron runs them, not Zero Spam's own code, so they aren't counted in the hook list above. You can add callbacks to them, but they are internal and may change.

| Event | Schedule | Scheduled by |
|---|---|---|
| `zerospam_async_share_detection` | Once, when a detection report is queued | `modules/class-zerospam.php` |
| `zerospam_send_rescue_link` | Once, when a rescue link is requested (unless [`zerospam_rescue_email_via_cron`](#zerospam_rescue_email_via_cron) returns `false`) | `core/class-rescuelink.php` |
| `zerospam_check_api_anomalies` | Hourly | `includes/class-apiusagealerts.php` |
| `zerospam_aggregate_api_data` | Daily | `includes/class-apiusagealerts.php` |
| `zerospam_aggregate_daily_stats` | Daily at 2 AM (multisite) | `includes/class-statsaggregator.php` |
| `zerospam_network_weekly_summary` | Weekly, when network notifications are on (multisite) | `includes/class-networknotifications.php` |
