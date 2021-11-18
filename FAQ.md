# Frequently Asked Questions (FAQ)

## What data is shared when _Usage Data Sharing_ is enabled?

The only data that's shared is the offending IP address, offense type (registration, comment, etc.), and basic site information like the name, URL, and site email. Emails are never shared with other parties and used only to help support requests. No personal data is shared. However, the user's IP address may be considered personal data under [GDPR](https://ico.org.uk/for-organisations/guide-to-data-protection/guide-to-the-general-data-protection-regulation-gdpr/key-definitions/what-is-personal-data/) and [CCPA](https://oag.ca.gov/privacy/ccpa).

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