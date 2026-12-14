
Action to save the response of the remote GET request.

## Auto-generated Example

```php
/**
 * Action to save the response of the remote GET request.
 *
 * @param array|\WP_Error $response 
 * @param string          $url 
 */
function my_activitypub_safe_remote_get_response_callback( array|\WP_Error $response, string $url ) {
    // Your code here.
}
add_action( 'activitypub_safe_remote_get_response', 'my_activitypub_safe_remote_get_response_callback', 10, 2 );
```

## Parameters

- *`array|\WP_Error`* `$response` The response of the remote GET request.
- *`string`* `$url` The URL endpoint.

## Files

- [includes/class-http.php:160](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L160)
```php
\do_action( 'activitypub_safe_remote_get_response', $response, $url )
```

- [includes/class-http.php:244](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L244)
```php
\do_action( 'activitypub_safe_remote_get_response', $response, $url )
```



[← All Hooks](Hooks)
