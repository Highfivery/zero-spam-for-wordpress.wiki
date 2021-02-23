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