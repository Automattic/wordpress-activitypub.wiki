
Fires after an ActivityPub Update activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Update activity has been handled.
 *
 * @param array                         $activity 
 * @param Activitypub\int[]             $user_ids 
 * @param bool                          $success 
 * @param WP_Comment|\WP_Post|\WP_Error $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_update_callback( array $activity, Activitypub\int[] $user_ids = null, bool $success, WP_Comment|\WP_Post|\WP_Error $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_update', 'my_activitypub_handled_update_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]|null`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Comment|\WP_Post|\WP_Error`* `$result` The updated post, comment, or error.

## Files

- [includes/handler/class-update.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-update.php#L128)
```php
\do_action( 'activitypub_handled_update', $activity, (array) $user_ids, $success, $result )
```

- [includes/handler/class-update.php:155](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-update.php#L155)
```php
\do_action( 'activitypub_handled_update', $activity, (array) $user_ids, $state, $actor )
```



[← All Hooks](Hooks)
