
Filters the remote object before the proxy resolves it.

Return an array to serve it without a cache lookup or a fetch.

## Auto-generated Example

```php
/**
 * Filters the remote object before the proxy resolves it.
 * 
 * Return an array to serve it without a cache lookup or a fetch.
 *
 * @param array        $object 
 * @param string|array $id 
 * @return array The filtered value.
 */
function my_activitypub_pre_http_get_remote_object_callback( array $object = null, string|array $id ) {
    // Your code here.
    return null;
}
add_filter( 'activitypub_pre_http_get_remote_object', 'my_activitypub_pre_http_get_remote_object_callback', 10, 2 );
```

## Parameters

- *`array|null`* `$object` The object, or null to let the proxy resolve it.
- *`string|array`* `$id` The ActivityPub id, acct, or object the caller asked for.

## Files

- [includes/class-proxy.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-proxy.php#L69)
```php
\apply_filters( 'activitypub_pre_http_get_remote_object', null, $id )
```



[← All Hooks](Hooks)
