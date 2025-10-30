
Fires after a Follow activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after a Follow activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param WP_Post|\WP_Error $remote_actor 
 * @return array The filtered value.
 */
function my_activitypub_handled_follow_callback( array $activity, Activitypub\int[] $user_ids, bool $success, WP_Post|\WP_Error $remote_actor ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_follow', 'my_activitypub_handled_follow_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Post|\WP_Error`* `$remote_actor` The remote actor/follower, or WP_Error if failed.

## Files

- [includes/handler/class-follow.php:75](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-follow.php#L75)
```php
\do_action( 'activitypub_handled_follow', $activity, (array) $user_ids, $success, $remote_actor )
```



[← All Hooks](Hooks)
