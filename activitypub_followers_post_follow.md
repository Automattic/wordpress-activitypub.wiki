# activitypub_followers_post_follow


Fires after a new follower has been added.

## Auto-generated Example

```php
/**
 * Fires after a new follower has been added.
 *
 * @param string $actor 
 * @param array  $activity 
 * @param int    $user_id 
 * @param mixed $\WP_Post|\WP_Error 
 */
function my_activitypub_followers_post_follow_callback( string $actor, array $activity, int $user_id, \WP_Post|\WP_Error ) {
    // Your code here.
}
add_action( 'activitypub_followers_post_follow', 'my_activitypub_followers_post_follow_callback', 10, 4 );
```

## Parameters

- *`string`* `$actor` The URL of the actor (follower) who initiated the follow.
- *`array`* `$activity` The complete activity data of the follow request.
- *`int`* `$user_id` The ID of the WordPress user being followed.
- `\WP_Post|\WP_Error` $remote_actor The Actor object containing the new follower's data. Other variable names: `$remote_actor`

## Files

- [includes/handler/class-follow.php:56](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-follow.php#L56)
```php
do_action( 'activitypub_followers_post_follow', $activity['actor'], $activity, $user_id, $remote_actor )
```



[← All Hooks](Hooks)
