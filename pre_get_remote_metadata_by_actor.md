
Filters the metadata before it is retrieved from a remote actor.

Passing a non-false value will effectively short-circuit the remote request,
returning that value instead.

Default false to continue with the remote request.

## Auto-generated Example

```php
/**
 * Filters the metadata before it is retrieved from a remote actor.
 * 
 * Passing a non-false value will effectively short-circuit the remote request,
 * returning that value instead.
 * 
 * Default false to continue with the remote request.
 *
 * @param mixed  $pre 
 * @param string $actor 
 * @return mixed The filtered value.
 */
function my_pre_get_remote_metadata_by_actor_callback( mixed $pre, string $actor ) {
    // Your code here.
    return $pre;
}
add_filter( 'pre_get_remote_metadata_by_actor', 'my_pre_get_remote_metadata_by_actor_callback', 10, 2 );
```

## Parameters

- *`mixed`* `$pre` The value to return instead of the remote metadata.
- *`string`* `$actor` The actor URL.

## Files

- [includes/functions-request.php:204](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-request.php#L204)
```php
\apply_filters( 'pre_get_remote_metadata_by_actor', false, $actor )
```



[← All Hooks](Hooks)
