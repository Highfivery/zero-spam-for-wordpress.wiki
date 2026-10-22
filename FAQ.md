# FAQ

## Which plugins does Zero Spam for WordPress protect?

* WordPress comments, user registration and login forms (and `wp-login.php` / XML-RPC for blocked IPs)
* [Gravity Forms](https://www.gravityforms.com/), [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), [WPForms](https://wordpress.org/plugins/wpforms-lite/), [Formidable Forms](https://wordpress.org/plugins/formidable/), [Fluent Forms](https://wordpress.org/plugins/fluentform/), [Elementor Pro](https://elementor.com/) forms, and [wpDiscuz](https://wordpress.org/plugins/wpdiscuz/) comment forms through the David Walsh check
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) registration and checkout
* [GiveWP](https://givewp.com/ref/1118/) donation forms (helps stop stolen-card testing)
* [ProfilePress](https://wordpress.org/plugins/wp-user-avatar/) registrations
* [Mailchimp for WordPress](https://wordpress.org/plugins/mailchimp-for-wp/) sign-ups

Any theme or plugin can integrate through the [hooks](Hooks).

## Does Zero Spam for WordPress block user IPs?

**Not on its own.** Visitors are blocked only when the site admin blocked them (an IP or a location) or when they appear on an enabled reputation list: [Stop Forum Spam](https://www.stopforumspam.com/), [Project Honeypot](https://www.projecthoneypot.org/) or the [Zero Spam](https://www.zerospam.org) Enhanced Protection service.

If a legitimate visitor is blocked, open *Dashboard → Zero Spam → Log* to see why. You can relax the confidence thresholds of the reputation checks or turn them off.

## I blocked myself. How do I get back in?

Try these in order:

1. **Email yourself a rescue link (5.7.14).** On the blocked page, open **Help for site owners**, enter the email address of an administrator account and press **Email me a rescue link**. Open the link in that email (on any device) and press **Let me back in**. That browser is let in for one hour, so you can log in and add your IP to **IP Whitelist** in *Settings → Zero Spam*. The link works once and expires after 15 minutes. If the address isn't an administrator's, nothing is sent, and the page says the same either way. Logged-in users are never blocked.
2. **Use the rescue key.** Define `ZEROSPAM_RESCUE_KEY` in `wp-config.php` (for example `define( 'ZEROSPAM_RESCUE_KEY', 'a-long-random-secret' );`) and visit any page with `?zerospam_rescue={YOUR_KEY}`, such as `https://example.com/wp-login.php?zerospam_rescue=a-long-random-secret`. All checks are bypassed in that browser for one hour.
3. **Rename the plugin.** If neither works (for example your site can't send email, or you use an `.htaccess` block method), rename `wp-content/plugins/zero-spam` to `zero-spam-disabled` over FTP, log in, then rename it back.

Since 5.7.14, activating or updating Zero Spam also saves your current IP address (public addresses only) as one it never locks out. Visitors from that address are still checked for spam. You can see and remove these addresses under **IP Whitelist** in *Settings → Zero Spam*. Developers can turn this off with the [`zerospam_admin_safe_ip_enabled`](Hooks#zerospam_admin_safe_ip_enabled) filter, or hide the rescue form with [`zerospam_rescue_form_enabled`](Hooks#zerospam_rescue_form_enabled).

**If every visitor, you included, suddenly sees "Your IP has been flagged as spam/malicious"**, your site is probably behind a CDN, load balancer or proxy (for example Hostinger CDN or Sucuri) that Zero Spam doesn't know about, so every visitor appears with the proxy's address. Get back in with one of the options above, then add the proxy's addresses under **Trusted Proxy IPs**; see the next question.

## My site is behind Cloudflare or another CDN. Does Zero Spam see the real visitor IP?

**Yes.** Cloudflare is recognised automatically. For any other CDN, load balancer or reverse proxy, list its IP addresses or ranges under *Settings → Zero Spam → Settings → Trusted Proxy IPs*, one per line (for example `203.0.113.0/24`), including internal hops such as a load balancer. Your host can tell you what they are. Behind both Cloudflare and your own proxy, your proxy must pass on Cloudflare's `CF-Connecting-IP` header.

Zero Spam only reads forwarded IP headers when the connection comes from one of those addresses, so visitors can't fake their IP. If many visitors appear to share one IP address, Zero Spam shows administrators a warning on its screens so you know to check this setting. Developers can add proxies with the [`zerospam_trusted_proxies`](Hooks#zerospam_trusted_proxies) filter.

## Does Zero Spam work with two-step login plugins like Defender Pro or Two Factor?

**Yes, since 5.7.14.** Zero Spam checks the username and password step of the login as before. Once that step succeeds, the later steps of the same login (such as entering a two-factor code from WPMU DEV Defender Pro or the Two Factor plugin) are not checked again. An expired or already-used page key, for example from a cached login page or the back button, no longer blocks the login with "Your IP has been flagged as spam/malicious": the visitor is let through, or asked to try again. Developers with custom login flows can use the [`zerospam_login_skip_check`](Hooks#zerospam_login_skip_check) filter.

## Why can't I access `wp-login.php` or XML-RPC any more?

Since 5.7.1 the plugin also blocks `wp-login.php` and `xmlrpc.php` for blocked IPs. Check your IP's reputation, or use the emailed rescue link on the blocked page or the rescue key (see above) to log in and whitelist your IP.

## What data is shared when *Usage Data Sharing* is enabled?

* the offending IP address and/or email address,
* the detection type (comment, registration, login, …),
* and basic site information: name, URL and site email.

Site emails are never shared with other parties; they are used for support and important announcements. No other personal data is shared, but an IP address may count as personal data under [GDPR](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/key-definitions/what-is-personal-data/) and [CCPA](https://oag.ca.gov/privacy/ccpa). Reports are queued and sent in batches by a single scheduled task.

## Does Zero Spam for WordPress check Jetpack comments?

**No.** There is no Jetpack comments integration; see [this support topic](https://wordpress.org/support/topic/incompatible-with-jetpack-comments).

## How do I keep the plugin fast?

Enable caching. Reputation results and geolocation lookups are cached so repeat visitors do not trigger new API calls; you can adjust the cache and API timeout settings on each provider's tab. On busy sites, lower **Maximum Log Entries** or turn off **Log Blocked IPs**.

## Does Zero Spam support WP-CLI and a REST API?

Yes. The [User Guide](Home) lists every `wp zerospam` command and the `zero-spam/v1` REST routes, and the plugin's *Settings → Zero Spam → Documentation* tab has full examples, including Application Password setup.

## Can I manage settings for a whole multisite network?

Yes. Network-activate the plugin, then use *Network Admin → Settings → Zero Spam Network* to set defaults, lock settings, apply them to sites, compare sites and manage templates. Locked settings cannot be changed by site administrators, through the settings page, the REST API or WP-CLI. Saving a site's settings keeps only the values that differ from the network's, so later changes to network defaults still reach the site.

## Are you getting an `ftp_fget` PHP warning?

Some hosts have trouble with the way WordPress accesses files. Add this to `wp-config.php` above `/* That's all, stop editing! Happy Pressing. */`:

```php
define( 'FS_METHOD', 'direct' );
```

On Pantheon, see their [known issues page](https://pantheon.io/docs/plugins-known-issues#define-fs_method) for the `$_ENV['PANTHEON_ENVIRONMENT']` variant.

## Where do I report a security issue?

Through the [Patchstack Vulnerability Disclosure Program](https://patchstack.com/database/vdp/zero-spam), which validates and triages reports. Please do not open a public GitHub issue for security bugs.
