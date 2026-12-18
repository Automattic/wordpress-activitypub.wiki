
Fires after an ActivityPub Dislike activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Dislike activity has been handled.
 *
 * @param array                                        $dislike 
 * @param Activitypub\int[]                            $user_ids 
 * @param bool                                         $success 
 * @param array|false|int|string|\WP_Comment|\WP_Error $result 
 */
function my_activitypub_handled_dislike_callback( array $dislike, Activitypub\int[] $user_ids, bool $success, array|false|int|string|\WP_Comment|\WP_Error $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_dislike', 'my_activitypub_handled_dislike_callback', 10, 4 );
```

## Parameters

- *`array`* `$dislike` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`array|false|int|string|\WP_Comment|\WP_Error`* `$result` The created comment, or the failure.

## Files

- [includes/handler/class-dislike.php:72](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-dislike.php#L72)
```php
\do_action( 'activitypub_handled_dislike', $dislike, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
