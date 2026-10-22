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

Define `ZEROSPAM_RESCUE_KEY` in `wp-config.php` and visit any page with `?zerospam_rescue={YOUR_KEY}`; all checks are bypassed in that browser for one hour so you can log in and add your IP to **IP Whitelist**. Logged-in users are never blocked. Without the key, rename `wp-content/plugins/zero-spam` over FTP to disable the plugin, log in, then rename it back.

## Why can't I access `wp-login.php` or XML-RPC any more?

Since 5.7.1 the plugin also blocks `wp-login.php` and `xmlrpc.php` for blocked IPs. Check your IP's reputation or use the rescue key above.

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
