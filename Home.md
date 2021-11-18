# User Guide

Thanks for choosing [WordPress Zero Spam](https://wordpress.org/plugins/zero-spam/) to protect your site from malicious and spam. It takes less than a minute to easily install, configure, and protect your website from these attacks.

Once installed and activated, you'll see an admin notice that'll allow you quickly configure Zero Spam's settings. From there, you can fine-tune the protection level based on your specific needs. You're in full control.

## Settings

### General Settings

* **Use Recommended Settings** - This will override &amp; update all settings using the typical configuration.
* **Usage Data Sharing** - With this enabled, you'll be contributing to [Zero Spam's detection database](https://www.zerospam.org/) and in turn prevent future attacks. [Learn more about what's shared](https://github.com/bmarshall511/wordpress-zero-spam/wiki/FAQ#what-data-is-shared-when-usage-data-sharing-is-enabled). 

## WP-CLI Commands

* `wp zerospam autoconfigure` &mdash; Auto-configures the plugin with recommended settings.
* `wp zerospam settings` &mdash; Lists all available plugin settings & their current values.
* `wp zerospam set --[setting_key]=[value]` &mdash; Updates a plugin setting.