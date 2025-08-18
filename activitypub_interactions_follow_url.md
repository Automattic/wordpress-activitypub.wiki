# activitypub_interactions_follow_url


Filters the URL used for following an ActivityPub actor.

## Auto-generated Example

```php
/**
 * Filters the URL used for following an ActivityPub actor.
 *
 * @param string $redirect_url 
 * @param string $uri 
 * @param array  $object 
 * @return string The filtered value.
 */
function my_activitypub_interactions_follow_url_callback( string $redirect_url, string $uri, array $object ) {
    // Your code here.
    return $redirect_url;
}
add_filter( 'activitypub_interactions_follow_url', 'my_activitypub_interactions_follow_url_callback', 10, 3 );
```

## Parameters

- *`string`* `$redirect_url` The URL to redirect to.
- *`string`* `$uri` The URI of the actor to follow.
- *`array`* `$object` The full actor object data.

## Files

- [includes/rest/class-interaction-controller.php:133](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-interaction-controller.php#L133)
```php
\apply_filters( 'activitypub_interactions_follow_url', $redirect_url, $uri, $object )
```



[← All Hooks](Hooks)
