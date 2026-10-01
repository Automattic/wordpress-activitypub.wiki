
Fires after a post has been updated from an outgoing Update activity.

## Auto-generated Example

```php
/**
 * Fires after a post has been updated from an outgoing Update activity.
 *
 * @param int   $post_id 
 * @param array $activity 
 * @param int   $user_id 
 */
function my_activitypub_outbox_updated_post_callback( int $post_id, array $activity, int $user_id ) {
    // Your code here.
}
add_action( 'activitypub_outbox_updated_post', 'my_activitypub_outbox_updated_post_callback', 10, 3 );
```

## Parameters

- *`int`* `$post_id` The updated post ID.
- *`array`* `$activity` The activity data.
- *`int`* `$user_id` The user ID.

## Files

- [includes/handler/outbox/class-update.php:112](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/outbox/class-update.php#L112)
```php
\do_action( 'activitypub_outbox_updated_post', $post->ID, $activity, $user_id )
```



[← All Hooks](Hooks)
