
Fires after an ActivityPub Like activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Like activity has been handled.
 *
 * @param array                                        $like 
 * @param Activitypub\int[]                            $user_ids 
 * @param bool                                         $success 
 * @param array|false|int|string|\WP_Comment|\WP_Error $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_like_callback( array $like, Activitypub\int[] $user_ids, bool $success, array|false|int|string|\WP_Comment|\WP_Error $result ) {
    // Your code here.
    return $like;
}
add_filter( 'activitypub_handled_like', 'my_activitypub_handled_like_callback', 10, 4 );
```

## Parameters

- *`array`* `$like` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`array|false|int|string|\WP_Comment|\WP_Error`* `$result` The WP_Comment object of the created like comment, or null if creation failed.

## Files

- [includes/handler/class-like.php:65](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-like.php#L65)
```php
\do_action( 'activitypub_handled_like', $like, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
