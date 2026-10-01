
Filter the client IP address used for rate limiting.

## Auto-generated Example

```php
/**
 * Filter the client IP address used for rate limiting.
 *
 * @param string $ip 
 * @return string The filtered value.
 */
function my_activitypub_client_ip_callback( string $ip ) {
    // Your code here.
    return $ip;
}
add_filter( 'activitypub_client_ip', 'my_activitypub_client_ip_callback' );
```

## Parameters

- *`string`* `$ip` The detected client IP address (empty when none could be determined).

## Files

- [includes/functions-request.php:301](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-request.php#L301)
```php
\apply_filters( 'activitypub_client_ip', $ip )
```



[← All Hooks](Hooks)
