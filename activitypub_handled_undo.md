
Fires after an ActivityPub Undo activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Undo activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param bool|\WP_Error    $result 
 */
function my_activitypub_handled_undo_callback( array $activity, Activitypub\int[] $user_ids, bool $success, bool|\WP_Error $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_undo', 'my_activitypub_handled_undo_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false on failure.
- *`bool|\WP_Error`* `$result` Whether the follower or the comment was removed, or the error why not.

## Files

- [includes/handler/class-undo.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-undo.php#L91)
```php
\do_action( 'activitypub_handled_undo', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
