
Fires before an HTTP POST request is made.

## Auto-generated Example

```php
/**
 * Fires before an HTTP POST request is made.
 *
 * @param string $url 
 * @param string $body 
 * @param int    $user_id 
 */
function my_activitypub_pre_http_post_callback( string $url, string $body, int $user_id = null ) {
    // Your code here.
}
add_action( 'activitypub_pre_http_post', 'my_activitypub_pre_http_post_callback', 10, 3 );
```

## Parameters

- *`string`* `$url` The URL endpoint.
- *`string`* `$body` The POST body.
- *`int|null`* `$user_id` The WordPress User ID, or null when signing with the Application key.

## Files

- [includes/class-http.php:49](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L49)
```php
\do_action( 'activitypub_pre_http_post', $url, $body, $user_id )
```



[← All Hooks](Hooks)
