# REST API

Since 6.0 the whole Zero Spam admin runs on its REST API, so anything you can do on its screens you can also script. All routes live under the namespace **`zero-spam/v1`**, at `/wp-json/zero-spam/v1/…`.

This page lists the route groups and who may use them. For request and response examples, Application Password setup and troubleshooting, open **Zero Spam → Help** in your site: the *REST API for settings* guide and the *Hooks and REST* developer reference. On a network, the *Network settings and management* guide and the [Network Settings Developer Guide](https://github.com/Highfivery/zero-spam-for-wordpress/blob/main/NETWORK_SETTINGS_DEVELOPER_GUIDE.md) cover the network routes.

## Authentication

Use an [Application Password](https://make.wordpress.org/core/2020/11/05/application-passwords-integration-guide/) for scripts and other servers, or the usual cookie and `X-WP-Nonce` header from JavaScript running in wp-admin.

```bash
curl -u "YOUR_USERNAME:YOUR_APP_PASSWORD" \
  "https://example.com/wp-json/zero-spam/v1/settings"
```

## Route groups

| Routes | Methods | Who may use them | What for |
|---|---|---|---|
| `settings` | GET, PATCH | `manage_options`; with `scope=network`, `manage_network_options` | Read and change settings. `scope` is `site`, `network` or `resolved` (read only, the default). `dry_run=1` checks a change without saving it. |
| `settings/schema` | GET | `manage_options` | Every settings section and setting: type, choices, default, where it appears, whether it is locked, where its value comes from (`locked`, `site`, `network`, `constant`, `default`) and the value. |
| `settings/actions/{action}` | POST | `manage_options` | The setting buttons: `autoconfigure`, `regenerate-honeypot`, `update-blocked-email-domains`, `update-disallowed-words`, `clear-error-log`, `test-alert-email`, `test-alert-notice`, `test-alert-webhook`, `refresh-htaccess`. |
| `settings/export`, `settings/import`, `settings/error-log` | GET, POST, GET | `manage_options` | Export and import settings as JSON; read the end of the site's error log. |
| `license` | GET, PUT, DELETE | `manage_options` | License status; save (it is checked first) or remove the key. |
| `stats/summary`, `stats/timeseries` | GET | `manage_options` | Detection counts and daily series. |
| `activity`, `activity/{id}`, `activity/bulk-delete` | GET, GET/DELETE, POST | `manage_options` | The activity log, with filters, sorting, paging and facets; one detection's details; delete several at once. |
| `rules/blocks`, `rules/blocks/{id}`, `rules/blocks/bulk`, `rules/blocks/bulk-delete` | GET/POST, GET/PUT/DELETE, POST, POST | `manage_options` | Blocked IPs and locations, permanent or with an end date. Ranges (CIDR) and loopback addresses are refused. |
| `rules/lists/{list}` | GET, PUT | `manage_options` | The lists `allowed-ips`, `email-domains` and `allowed-words`. A `PUT` sends only what to add and remove. |
| `rules/no-lockout`, `rules/no-lockout/{ip}` | GET, DELETE | `manage_options` | The administrator addresses Zero Spam never locks out. Removing your own address while it is blocked answers 409 `rest_would_lock_out` unless you confirm. |
| `rules/network-blocks` | GET | `manage_options` (multisite only) | The addresses the network blocks on every site, read-only. |
| `undo/{token}` | POST | `manage_options` | Undo a deletion or removal within two minutes. The token comes with the deletion's answer and works once, for the same user on the same site. |
| `protection/modules` | GET | `manage_options` | Each protection module: on or off, last detection and recent counts. |
| `self-test` | POST | `manage_options` | Run "Test my protection". |
| `news` | GET | `manage_options` | The Zero Spam news shown in the admin (when the news is on). |
| `api-usage`, `api-usage/export` | GET | `manage_options`, with API monitoring turned on | Zero Spam API usage statistics. |
| `network/overview`, `network/sites`, `network/comparison`, `network/stats`, `network/blocks`, `network/blocks/{id}`, `network/notifications` | GET (POST, DELETE, PUT where they apply) | `manage_network_options` (multisite only) | The network page: overview, sites, comparison, statistics, network-wide blocks, notification preferences. |
| `network-settings` and its sub-routes (`{key}`, `{key}/lock`, `{key}/unlock`, `apply-all`, `site/{id}`, `site/{id}/reset`, `compare`, `status`, `audit`, `export`, `import`, `templates`, `templates/{slug}`, `templates/{slug}/apply`) | GET, POST, PUT, DELETE | `manage_network_options` (multisite only) | Network defaults, locks, templates, the audit log, import and export. |

A site administrator gets 403 on every `network/*` and `network-settings/*` route. On a network, every route reads and writes the current site (or, for network routes, the current network) only.

### Internal routes

The `ui/*` routes (`ui/prefs`, `ui/help/docs`, `ui/onboarding`, `ui/notices/{id}/dismiss`) serve the admin screens themselves: display preferences, the Help guides, first-run setup and notice dismissals. They may change without notice; don't build on them.

### Public route

`GET /wp-json/zero-spam/v5/davidwalsh-key` is public by design: it hands out the short-lived, per-visitor key the David Walsh check needs on cached pages. It is not part of `zero-spam/v1`.

## Secrets are write-only

License keys, API keys and access tokens, and alert webhook addresses can be set over REST but are never returned:

* Reading a setting that holds one returns whether it is set and where it comes from (and a short hint such as `••••a1b2` where the route provides one), never the value.
* `settings/export` and `network-settings/export` leave them out. `settings/import` skips them unless you ask for them with `include_secrets`.
* Network audit entries and the settings change emails show them masked.

## Errors and paging

* Invalid input answers 400 `rest_invalid_param`, with the failing fields in `data.params`.
* On a network site, a change that includes a setting the network administrator locked answers 403 `rest_setting_locked`, with the keys in `data.locked_keys`.
* Lists that page take `page` and `per_page` (at most 100) and answer with the `X-WP-Total` and `X-WP-TotalPages` headers. WordPress's `_fields` parameter works as usual to trim an answer.

## Changing what the settings route accepts

The `zero_spam_rest_settings_read_capability`, `zero_spam_rest_settings_update_capability` and `zero_spam_rest_settings_whitelist` filters change who may use `settings` and which settings it accepts. See [Hooks](Hooks#filters-rest-api).
