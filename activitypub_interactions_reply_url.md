# activitypub_interactions_reply_url


Filters the URL used for replying to an ActivityPub object.

By default, this redirects to the WordPress post editor with the in_reply_to parameter set.

## Auto-generated Example

```php
/**
 * Filters the URL used for replying to an ActivityPub object.
 * 
 * By default, this redirects to the WordPress post editor with the in_reply_to parameter set.
 *
 * @param string $redirect_url 
 * @param string $uri 
 * @param array  $object 
 * @return string The filtered value.
 */
function my_activitypub_interactions_reply_url_callback( string $redirect_url, string $uri, array $object ) {
    // Your code here.
    return $redirect_url;
}
add_filter( 'activitypub_interactions_reply_url', 'my_activitypub_interactions_reply_url_callback', 10, 3 );
```

## Parameters

- *`string`* `$redirect_url` The URL to redirect to.
- *`string`* `$uri` The URI of the object to reply to.
- *`array`* `$object` The full object data being replied to.

## Files

- [includes/rest/class-interaction-controller.php:164](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-interaction-controller.php#L164)
```php
\apply_filters( 'activitypub_interactions_reply_url', $redirect_url, $uri, $object )
```



[← All Hooks](Hooks)
