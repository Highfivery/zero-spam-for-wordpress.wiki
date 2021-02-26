## Filter Reference

### `apply_filters( 'zerospam_detection_title', string $title, string $setting_msg_key = false )`

Applied to the detection meta title.

#### Parameters

* `$title` _(string)_ The detection meta title.
* `$setting_msg_key` _(string)_ Setting message key.

#### Example
```php
add_filter(
  'zerospam_detection_title',
  function( $title, $setting_msg_key ) {
    // Alter the title here.
    return $title;
  }
);
````

### `apply_filters( 'zerospam_detection_message', string $message, string $setting_msg_key = false )`

Applied to the detection message.

#### Parameters

* `$message` _(string)_ The detection message.
* `$setting_msg_key` _(string)_ Setting message key.

#### Example
```php
add_filter(
  'zerospam_detection_message',
  function( $message, $setting_msg_key ) {
    // Alter the message here.
    return $message;
  }
);
````

### `apply_filters( 'zerospam_get_ip', string $ip )`

Applied to the IP address used by WordPress Zero Spam.

#### Parameters

`$ip` _(string)_ The user's IP address.

#### Example
```php
add_filter(
  'zerospam_get_ip',
  function( $ip ) {
    // Alter the IP address here.
    return $ip;
  }
);
````

### `apply_filters( 'zerospam_settings', array $settings )`

Applied to all available WordPress Zero Spam settings.

#### Parameters

`$settings` _(array)_ Available WordPress Zero Spam settings.

#### Example
```php
add_filter(
  'zerospam_settings',
  function( $settings ) {
    // Alter the settings array here.
    return $settings;
  }
);
````

### `apply_filters( 'zerospam_types', array $types )`

Applied to the WordPress Zero Spam log types.

#### Parameters

`$types` _(array)_ Available log types.

#### Example
```php
add_filter(
  'zerospam_types',
  function( $types ) {
    // Add a custom log type.
    $types['custom_type_key'] = 'Custom Type Name';

    return $types;
  }
);
````

### `apply_filters( 'zerospam_setting_sections', array $sections )`

Applied to the WordPress Zero Spam available option sections.

#### Parameters

`$sections` _(string)_ Array of available sections.

#### Example
```php
add_filter(
  'zerospam_setting_sections',
  function( $sections ) {
    // Alter the sections here.
    return $sections;
  }
);
````

### `apply_filters( 'zerospam_countries', array $countries )`

Applied to the list of countries.

#### Parameters

`$countries` _(array)_ Available countries.

#### Example
```php
add_filter(
  'zerospam_countries',
  function( $countries ) {
    // Alter the countries array here.
    return $countries;
  }
);
````

## Action Reference

### `do_action( 'zerospam_loaded' )`

Fires when WordPress Zero Spam was fully loaded and instantiated.

### `do_action( 'zerospam_init' )`

Fires on WordPress Zero Spam `init`, after WordPress Zero Spam has finished loading but before any headers are sent.