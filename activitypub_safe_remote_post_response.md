
Action to save the response of the remote POST request.

## Auto-generated Example

```php
/**
 * Action to save the response of the remote POST request.
 *
 * @param array|\WP_Error $response 
 * @param string          $url 
 * @param string          $body 
 * @param int             $user_id 
 */
function my_activitypub_safe_remote_post_response_callback( array|\WP_Error $response, string $url, string $body, int $user_id = null ) {
    // Your code here.
}
add_action( 'activitypub_safe_remote_post_response', 'my_activitypub_safe_remote_post_response_callback', 10, 4 );
```

## Parameters

- *`array|\WP_Error`* `$response` The response of the remote POST request.
- *`string`* `$url` The URL endpoint.
- *`string`* `$body` The Post Body.
- *`int|null`* `$user_id` The WordPress User-ID, or null when signing with the Application key.

## Files

- [includes/class-http.php:110](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L110)
```php
\do_action( 'activitypub_safe_remote_post_response', $response, $url, $body, $user_id )
```



[← All Hooks](Hooks)
