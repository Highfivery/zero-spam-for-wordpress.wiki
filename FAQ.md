## What plugins are supported by Zero Spam for WordPress?

* Protects comments, user registration &amp; login forms
* Protects [GiveWP](https://givewp.com/ref/1118/) forms & helps prevent testing stolen credit cards
* Protects [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) form submissions
* Protects [Gravity Forms](https://www.gravityforms.com/), [Contact Form 7](https://wordpress.org/plugins/contact-form-7/), [WPForms](https://wordpress.org/plugins/wpforms-lite/), [Formidable Form Builder](https://wordpress.org/plugins/formidable/) & [Fluent Forms](https://wordpress.org/plugins/fluentform/) forms
* Protects [MemberPress](https://memberpress.com/) & [WooCommerce](https://wordpress.org/plugins/woocommerce/) registrations
* Protects [Mailchimp for WordPress](https://wordpress.org/plugins/mailchimp-for-wp/) sign-ups
* and **can be integrated into any existing theme or plugin**


## What data is shared when _Usage Data Sharing_ is enabled?

* the offending IP and/or email address, 
* offense type (registration, comment, etc.), 
* and basic site information like the name, URL, and site email. 

Site emails are never shared with other parties and are used to help support requests & provide important announcements. No personal data is shared. However, the user's IP address may be considered personal data under [GDPR](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/key-definitions/what-is-personal-data/) and [CCPA](https://oag.ca.gov/privacy/ccpa).

## Does WordPress Zero Spam block user IPs?

**Not by itself.** WordPress Zero Spam does not block IP addresses by itself. Visitors that are getting blocked have either been manually blocked by the site admin or appear in one of the IP blacklists like [Stop Forum Spam](https://www.stopforumspam.com/), [Project Honeypot](https://www.projecthoneypot.org/), or the [Zero Spam IP database](https://www.zerospam.org/).

If a legitimate user is getting blocked, check the Log (*Admin > Dashboard > Zero Spam > Log*) to get further details why they were blocked. You can adjust how strict the 3rd-party blacklist checks are or disable those if you find that your users are prone to being flagged as spam/malicious.

## Does WordPress Zero Spam protect Jetpack comments?

**No.** WordPress Zero Spam is unable to integrate Jetpack. For more information, see [https://wordpress.org/support/topic/incompatible-with-jetpack-comments](https://wordpress.org/support/topic/incompatible-with-jetpack-comments).

## How do I boost the performance of WordPress Zero Spam? 

**Enabled caching.** Caching is highly recommended and will prevent repeated calls to third-party API and access checks on each page visit.

You can also adjust the cache and API timeout settings in admin depending on your server and specific needs.

## What WordPress Zero Spam WP-CLI commands are available?

* `wp zerospam autoconfigure` &mdash; Auto-configures with recommended settings.
* `wp zerospam settings` &mdash; Displays all plugin settings.
* `wp zerospam set --[SETTING_KEY]=[VALUE]` &mdash; Updates a plugin setting.

## Are you getting a `ftp_fget` PHP warning?

Some hosts have issues with they way they access files. If you're seeing a `ftp_fget` PHP notice, setting the `FS_METHOD` constant to `direct` in `wp-config.php` above the line `/* That's all, stop editing! Happy Pressing. */` should solve the problem:

`define('FS_METHOD', 'direct');`

If hosting with Pantheon, see their [known issues page](https://pantheon.io/docs/plugins-known-issues#define-fs_method) for more information and what to do to resolve it with their `$_ENV['PANTHEON_ENVIRONMENT']` variable check.