
Fires after an ActivityPub Undo activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Undo activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param WP_Comment|string $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_undo_callback( array $activity, Activitypub\int[] $user_ids, bool $success, WP_Comment|string $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_undo', 'my_activitypub_handled_undo_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false on failure.
- *`WP_Comment|string`* `$result` The target, based on the activity that is being undone.

## Files

- [includes/handler/class-undo.php:48](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-undo.php#L48)
```php
\do_action( 'activitypub_handled_undo', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
