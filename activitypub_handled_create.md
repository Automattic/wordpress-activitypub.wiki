
Fires after an ActivityPub Create activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Create activity has been handled.
 *
 * @param array                            $activity 
 * @param int                              $user_id 
 * @param bool                             $success 
 * @param array|string|int|\WP_Error|false $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_create_callback( array $activity, int $user_id, bool $success, array|string|int|\WP_Error|false $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_create', 'my_activitypub_handled_create_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`int`* `$user_id` The local user ID.
- *`bool`* `$success` True on success, false otherwise.
- *`array|string|int|\WP_Error|false`* `$result` The WP_Comment object of the created comment, or null if creation failed.

## Files

- [includes/handler/class-create.php:80](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L80)
```php
\do_action( 'activitypub_handled_create', $activity, $user_id, $success, $result )
```



[← All Hooks](Hooks)
