
Fires after an ActivityPub Move activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Move activity has been handled.
 *
 * @param array             $activity 
 * @param int               $user_id 
 * @param bool              $success 
 * @param Activitypub\mixed $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_move_callback( array $activity, int $user_id, bool $success, Activitypub\mixed $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_move', 'my_activitypub_handled_move_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`int`* `$user_id` The local user ID, or null if not applicable.
- *`bool`* `$success` True on success, false otherwise.
- *`Activitypub\mixed`* `$result` The result of the operation (e.g., post ID, WP_Error, or status).

## Files

- [includes/handler/class-move.php:103](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-move.php#L103)
```php
\do_action( 'activitypub_handled_move', $activity, $user_id, $success, $result )
```



[← All Hooks](Hooks)
