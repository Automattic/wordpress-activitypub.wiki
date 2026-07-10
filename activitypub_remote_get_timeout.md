
Filters the timeout duration for remote GET requests in ActivityPub.

## Auto-generated Example

```php
/**
 * Filters the timeout duration for remote GET requests in ActivityPub.
 *
 * @param int $timeout 
 * @return int The filtered value.
 */
function my_activitypub_remote_get_timeout_callback( int $timeout ) {
    // Your code here.
    return $timeout;
}
add_filter( 'activitypub_remote_get_timeout', 'my_activitypub_remote_get_timeout_callback' );
```

## Parameters

- *`int`* `$timeout` The timeout value in seconds. Default 10 seconds.

## Files

- [includes/class-http.php:162](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L162)
```php
\apply_filters( 'activitypub_remote_get_timeout', 10 )
```



[← All Hooks](Hooks)
