
Fires after an ActivityPub Move activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Move activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param mixed             $result 
 */
function my_activitypub_handled_move_callback( array $activity, Activitypub\int[] $user_ids, bool $success, mixed $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_move', 'my_activitypub_handled_move_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`mixed`* `$result` The result of the operation (e.g., post ID, WP_Error, or status).

## Files

- [includes/handler/class-move.php:138](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-move.php#L138)
```php
\do_action( 'activitypub_handled_move', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
