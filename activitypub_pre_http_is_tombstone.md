# activitypub_pre_http_is_tombstone


Fires before checking if the URL is a tombstone.

## Auto-generated Example

```php
/**
 * Fires before checking if the URL is a tombstone.
 *
 * @param string $url 
 * @return string The filtered value.
 */
function my_activitypub_pre_http_is_tombstone_callback( string $url ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_pre_http_is_tombstone', 'my_activitypub_pre_http_is_tombstone_callback' );
```

## Parameters

- *`string`* `$url` The URL to check.

## Files

- [includes/class-http.php:190](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L190)
```php
\do_action( 'activitypub_pre_http_is_tombstone', $url )
```



[← All Hooks](Hooks)
