
Fires after an ActivityPub Update activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Update activity has been handled.
 *
 * @param array                         $activity 
 * @param int                           $user_id 
 * @param bool                          $success 
 * @param WP_Comment|\WP_Post|\WP_Error $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_update_callback( array $activity, int $user_id, bool $success, WP_Comment|\WP_Post|\WP_Error $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_update', 'my_activitypub_handled_update_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`int`* `$user_id` The local user ID.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Comment|\WP_Post|\WP_Error`* `$result` The updated post, comment, or error.

## Files

- [includes/handler/class-update.php:106](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-update.php#L106)
```php
\do_action( 'activitypub_handled_update', $activity, $user_id, $success, $result )
```

- [includes/handler/class-update.php:133](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-update.php#L133)
```php
\do_action( 'activitypub_handled_update', $activity, $user_id, $state, $actor )
```



[← All Hooks](Hooks)
