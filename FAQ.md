# FAQ

Menu paths on this page are for version 6.0. If you're coming from 5.x, [Upgrading to 6.0](Upgrading-to-6.0) shows where each old screen went.

## Which plugins does Zero Spam for WordPress protect?

* WordPress comments, user registration and login forms (and `wp-login.php` / XML-RPC for blocked IPs)
* [Gravity Forms](https://www.gravityforms.com/), [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), [WPForms](https://wordpress.org/plugins/wpforms-lite/), [Formidable Forms](https://wordpress.org/plugins/formidable/), [Fluent Forms](https://wordpress.org/plugins/fluentform/), [Elementor Pro](https://elementor.com/) forms, and [wpDiscuz](https://wordpress.org/plugins/wpdiscuz/) comment forms through the David Walsh check
* [WooCommerce](https://wordpress.org/plugins/woocommerce/) registration and checkout
* [GiveWP](https://givewp.com/ref/1118/) donation forms (helps stop stolen-card testing)
* [ProfilePress](https://wordpress.org/plugins/wp-user-avatar/) registrations
* [Mailchimp for WordPress](https://wordpress.org/plugins/mailchimp-for-wp/) sign-ups

Turn each one on or off under *Zero Spam → Protection*: WordPress's own forms are on the **Detection** tab, form plugins on **Integrations**. A plugin that isn't active shows as an "Install and activate" card. Any theme or plugin can integrate through the [hooks](Hooks).

## Where did the old Zero Spam screens go?

Version 6.0 replaced them with one **Zero Spam** menu below *Comments*. Old links and bookmarks redirect to the page that replaced them:

| 5.x screen | 6.0 page |
|---|---|
| Dashboard → Zero Spam (Reports) | Zero Spam → Activity → Reports |
| Dashboard → Zero Spam → Log | Zero Spam → Activity |
| Blocked IPs / Blocked Locations | Zero Spam → Rules → Blocked IPs / Blocked locations |
| Settings → Zero Spam (module tabs) | Zero Spam → Protection (each module has a card) |
| Settings → Zero Spam → Settings, API Monitoring, Debug, Import/Export, Error Log | Zero Spam → Settings tabs |
| Settings → Zero Spam → Documentation | Zero Spam → Help |
| Network Admin → Settings → Zero Spam Network / Zero Spam Stats | Network Admin → Zero Spam (Network stats tab) |

## Does Zero Spam for WordPress block user IPs?

**Not on its own.** Visitors are blocked only when the site admin blocked them (an IP or a location), the network administrator blocked them on every site, or they appear on an enabled reputation list: [Stop Forum Spam](https://www.stopforumspam.com/), [Project Honeypot](https://www.projecthoneypot.org/) or the [Zero Spam](https://www.zerospam.org) Enhanced Protection service.

If a legitimate visitor is blocked, look them up under *Zero Spam → Activity* and open the entry to see why. From there you can allow their address. You can also relax the confidence thresholds of the reputation checks or turn them off under *Zero Spam → Protection → Intelligence*.

## I blocked myself. How do I get back in?

Try these in order:

1. **Email yourself a rescue link.** On the blocked page, open **Help for site owners**, enter the email address of an administrator account and press **Email me a rescue link**. Open the link in that email (on any device) and press **Let me back in**. That browser is let in for one hour, so you can log in and add your IP address under *Zero Spam → Rules → Allowed IPs*. The link works once and expires after 15 minutes; a used or expired link opens a page where you can ask for a new one. If the address isn't an administrator's, nothing is sent, and the page says the same either way. Logged-in users are never blocked.
2. **Use the rescue key.** Define `ZEROSPAM_RESCUE_KEY` in `wp-config.php` (for example `define( 'ZEROSPAM_RESCUE_KEY', 'a-long-random-secret' );`) and visit any page with `?zerospam_rescue={YOUR_KEY}`, such as `https://example.com/wp-login.php?zerospam_rescue=a-long-random-secret`. All checks are bypassed in that browser for one hour. *Zero Spam → Settings → Advanced* shows a **Rescue mode** card that says whether the key is set.
3. **Rename the plugin.** If neither works (for example your site can't send email, or you use an `.htaccess` block method), rename `wp-content/plugins/zero-spam` to `zero-spam-disabled` over FTP, log in, then rename it back.

Activating or updating Zero Spam also saves your current IP address (public addresses only) as one it never locks out. Visitors from that address are still checked for spam. You can see and remove these addresses under *Zero Spam → Rules → No-lockout addresses*. Removing your own address while it is blocked asks you to confirm first. Developers can turn this off with the [`zerospam_admin_safe_ip_enabled`](Hooks#zerospam_admin_safe_ip_enabled) filter, or hide the rescue form with [`zerospam_rescue_form_enabled`](Hooks#zerospam_rescue_form_enabled).

**If every visitor, you included, suddenly sees "Your IP has been flagged as spam/malicious"**, your site is probably behind a CDN, load balancer or proxy (for example Hostinger CDN or Sucuri) that Zero Spam doesn't know about, so every visitor appears with the proxy's address. Get back in with one of the options above, then add the proxy's addresses under **Trusted proxies**; see the next question.

## My site is behind Cloudflare or another CDN. Does Zero Spam see the real visitor IP?

**Yes.** Cloudflare is recognised automatically. For any other CDN, load balancer or reverse proxy, list its IP addresses or ranges under *Zero Spam → Settings → Advanced → Trusted proxies*, one per line (for example `203.0.113.0/24`), including internal hops such as a load balancer. Your host can tell you what they are. Behind both Cloudflare and your own proxy, your proxy must pass on Cloudflare's `CF-Connecting-IP` header.

Zero Spam only reads forwarded IP headers when the connection comes from one of those addresses, so visitors can't fake their IP. If many visitors appear to share one IP address, Zero Spam warns administrators on its screens (the Overview lists it under **Needs attention**) so you know to check this setting. Developers can add proxies with the [`zerospam_trusted_proxies`](Hooks#zerospam_trusted_proxies) filter.

## What does the IP Allowlist do?

Addresses on the IP Allowlist (*Zero Spam → Rules → Allowed IPs*; called "IP Whitelist" before 6.0, the option key `ip_whitelist` is unchanged) skip every Zero Spam check: blocks, reputation lookups and form checks. That includes addresses the network administrator blocked on every site. Use it for your own office or server addresses.

The **No-lockout addresses** list is different: those addresses can never be locked out by a block, but their comments and form submissions are still checked for spam.

On a multisite network, a site uses the network's IP Allowlist until the site keeps a list of its own: the Allowed IPs tab then shows the network's list read-only, with **Customize for this site** to start a site list. If the network administrator locked the list, it shows **Locked by network** and cannot be changed on the site.

## Does Zero Spam work with two-step login plugins like Defender Pro or Two Factor?

**Yes, since 5.7.14.** Zero Spam checks the username and password step of the login as before. Once that step succeeds, the later steps of the same login (such as entering a two-factor code from WPMU DEV Defender Pro or the Two Factor plugin) are not checked again. An expired or already-used page key, for example from a cached login page or the back button, no longer blocks the login with "Your IP has been flagged as spam/malicious": the visitor is let through, or asked to try again. Developers with custom login flows can use the [`zerospam_login_skip_check`](Hooks#zerospam_login_skip_check) filter.

## Why can't I access `wp-login.php` or XML-RPC any more?

Since 5.7.1 the plugin also blocks `wp-login.php` and `xmlrpc.php` for blocked IPs. Check your IP's reputation, or use the emailed rescue link on the blocked page or the rescue key (see above) to log in and allow your IP.

Zero Spam also turns XML-RPC off for everyone by default, because bots use it to try many passwords at once. If an app you use needs it, such as the WordPress mobile app or Jetpack, turn off **Disable XML-RPC** under *Zero Spam → Protection → Detection → Security* (a switch since 6.0).

## What data is shared when *Usage Data Sharing* is enabled?

Each detection is reported to zerospam.org in the background with:

* the detection type and reason,
* the visitor's IP address, and the email address and names entered in the blocked submission (if any),
* your site's domain, name, tagline, administrator email address, language, WordPress version and plugin version.

Site emails are never shared with other parties; they are used for support and important announcements. An IP address may count as personal data under [GDPR](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/key-definitions/what-is-personal-data/) and [CCPA](https://oag.ca.gov/privacy/ccpa). The readme's *External services* section lists everything each optional service receives.

## Does deleting Zero Spam remove its data?

**Yes, by default.** Deleting the plugin on the Plugins screen removes its settings, activity log, blocked IPs and locations, API usage data and statistics. To keep them for a later reinstall, turn off **Delete Data on Uninstall** under *Zero Spam → Settings → Logging & data* before you delete the plugin. On a network, each site follows its own setting, and the network's setting decides for the network-wide data.

## Does Zero Spam for WordPress check Jetpack comments?

**No.** There is no Jetpack comments integration; see [this support topic](https://wordpress.org/support/topic/incompatible-with-jetpack-comments).

## How do I keep the plugin fast?

Enable caching. Reputation results and geolocation lookups are cached so repeat visitors do not trigger new API calls; you can adjust the cache and API timeout settings on each provider's card under *Zero Spam → Protection → Intelligence*. On busy sites, lower the number of log entries kept or turn off logging of blocked IPs under *Zero Spam → Settings → Logging & data*.

## Does Zero Spam support WP-CLI and a REST API?

Yes. The [User Guide](Home#wp-cli-commands) lists every `wp zerospam` command, the [REST API](REST-API) page lists the `zero-spam/v1` route groups, and *Zero Spam → Help* has the full examples, including Application Password setup.

## Can I manage settings for a whole multisite network?

Yes. Network-activate the plugin, then open **Zero Spam** in the Network Admin to set network defaults, lock settings, apply templates, compare sites, read the audit log and block addresses on every site.

A setting's value is decided in this order: **a locked network value, then the site's own value, then the network default, then the plugin default.** Locked settings cannot be changed by site administrators, through the site's admin, the REST API or WP-CLI. A site that never changed a setting follows the network default, including later changes to it. **Apply to all sites** on the network page's Overview makes sites that changed an unlocked network setting follow the network again (their own license and API keys and webhook address are kept). License keys, API keys and webhook addresses are never shown in full, on the network page or to sites.

## Are you getting an `ftp_fget` PHP warning?

Some hosts have trouble with the way WordPress accesses files. Add this to `wp-config.php` above `/* That's all, stop editing! Happy Pressing. */`:

```php
define( 'FS_METHOD', 'direct' );
```

On Pantheon, see their [known issues page](https://pantheon.io/docs/plugins-known-issues#define-fs_method) for the `$_ENV['PANTHEON_ENVIRONMENT']` variant.

## Where do I report a security issue?

Through the [Patchstack Vulnerability Disclosure Program](https://patchstack.com/database/vdp/zero-spam), which validates and triages reports. Please do not open a public GitHub issue for security bugs.
