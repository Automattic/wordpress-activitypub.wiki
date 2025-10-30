
Fires after an ActivityPub Create activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Create activity has been handled.
 *
 * @param array                         $activity 
 * @param Activitypub\int[]             $user_ids 
 * @param bool                          $success 
 * @param WP_Comment|\WP_Post|\WP_Error $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_create_callback( array $activity, Activitypub\int[] $user_ids, bool $success, WP_Comment|\WP_Post|\WP_Error $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_create', 'my_activitypub_handled_create_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Comment|\WP_Post|\WP_Error`* `$result` The WP_Comment object of the created comment, or null if creation failed.

## Files

- [includes/handler/class-create.php:63](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L63)
```php
\do_action( 'activitypub_handled_create', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
