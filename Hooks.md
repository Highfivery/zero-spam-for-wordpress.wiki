## Filter Reference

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

## Action Reference

### `do_action( 'zerospam_loaded' )`

Fires when WordPress Zero Spam was fully loaded and instantiated.

### `do_action( 'zerospam_init' )`

Fires on WordPress Zero Spam `init`, after WordPress Zero Spam has finished loading but before any headers are sent.