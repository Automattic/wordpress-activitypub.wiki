
Filters the preemptive return value of a remote object request.

This is an explicit in-process override (used for caching and tests), not
untrusted network data, so it is returned as-is without self-confirmation.

## Auto-generated Example

```php
/**
 * Filters the preemptive return value of a remote object request.
 * 
 * This is an explicit in-process override (used for caching and tests), not
 * untrusted network data, so it is returned as-is without self-confirmation.
 *
 * @param array|string $response 
 * @param array|string $url_or_object 
 * @return array|string The filtered value.
 */
function my_activitypub_pre_http_get_remote_object_callback( array|string $response = null, array|string $url_or_object = null ) {
    // Your code here.
    return null;
}
add_filter( 'activitypub_pre_http_get_remote_object', 'my_activitypub_pre_http_get_remote_object_callback', 10, 2 );
```

## Parameters

- *`array|string|null`* `$response` The response.
- *`array|string|null`* `$url_or_object` The Object or the Object URL.

## Files

- [includes/class-http.php:300](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L300)
```php
\apply_filters( 'activitypub_pre_http_get_remote_object', null, $url_or_object )
```



[← All Hooks](Hooks)
