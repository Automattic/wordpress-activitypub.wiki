# activitypub_followers_pre_remove_follower


Fires before a Follower is removed.

## Auto-generated Example

```php
/**
 * Fires before a Follower is removed.
 *
 * @param WP_Post                    $post 
 * @param int                        $user_id 
 * @param Activitypub\Activity\Actor $actor 
 * @return WP_Post The filtered value.
 */
function my_activitypub_followers_pre_remove_follower_callback( WP_Post $post, int $user_id, Activitypub\Activity\Actor $actor ) {
    // Your code here.
    return $post;
}
add_filter( 'activitypub_followers_pre_remove_follower', 'my_activitypub_followers_pre_remove_follower_callback', 10, 3 );
```

## Parameters

- *`WP_Post`* `$post` The remote Actor object.
- *`int`* `$user_id` The ID of the WordPress User.
- *`Activitypub\Activity\Actor`* `$actor` The remote Actor object.

## Files

- [includes/collection/class-followers.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-followers.php#L91)
```php
\do_action( 'activitypub_followers_pre_remove_follower', $post, $user_id, Actors::get_actor( $post ) )
```



[← All Hooks](Hooks)
