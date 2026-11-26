
Fires after an ActivityPub Move activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Move activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param int               $result 
 */
function my_activitypub_handled_move_callback( array $activity, Activitypub\int[] $user_ids, bool $success, int $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_move', 'my_activitypub_handled_move_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` Always true; a Move that is not handled returns before this action.
- *`int`* `$result` The post ID of the new actor.

## Files

- [includes/handler/class-move.php:113](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-move.php#L113)
```php
\do_action( 'activitypub_handled_move', $activity, (array) $user_ids, true, $result )
```



[← All Hooks](Hooks)
