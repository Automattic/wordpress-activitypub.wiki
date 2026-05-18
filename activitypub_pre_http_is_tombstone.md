
Fires before checking if the URL is a tombstone.

## Auto-generated Example

```php
/**
 * Fires before checking if the URL is a tombstone.
 *
 * @param string $url 
 */
function my_activitypub_pre_http_is_tombstone_callback( string $url ) {
    // Your code here.
}
add_action( 'activitypub_pre_http_is_tombstone', 'my_activitypub_pre_http_is_tombstone_callback' );
```

## Parameters

- *`string`* `$url` The URL to check.

## Files

- [includes/class-tombstone.php:96](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-tombstone.php#L96)
```php
\do_action( 'activitypub_pre_http_is_tombstone', $url )
```



[← All Hooks](Hooks)
