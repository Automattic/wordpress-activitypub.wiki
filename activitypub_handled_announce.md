
Fires after an ActivityPub Announce activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Announce activity has been handled.
 *
 * @param array                            $activity 
 * @param Activitypub\int[]                $user_ids 
 * @param bool                             $success 
 * @param array|string|int|\WP_Error|false $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_announce_callback( array $activity, Activitypub\int[] $user_ids, bool $success, array|string|int|\WP_Error|false $result ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_announce', 'my_activitypub_handled_announce_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`array|string|int|\WP_Error|false`* `$result` The WP_Comment object of the created announce/repost comment, or null if creation failed.

## Files

- [includes/handler/class-announce.php:131](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L131)
```php
\do_action( 'activitypub_handled_announce', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
