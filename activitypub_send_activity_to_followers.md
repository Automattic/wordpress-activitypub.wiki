# activitypub_send_activity_to_followers


Filters whether to send an Activity to followers.

## Auto-generated Example

```php
/**
 * Filters whether to send an Activity to followers.
 *
 * @param bool                 $send_activity_to_followers 
 * @param Activitypub\Activity $activity 
 * @param int                  $actor_id 
 * @param WP_Post              $outbox_item 
 * @return bool The filtered value.
 */
function my_activitypub_send_activity_to_followers_callback( bool $send_activity_to_followers, Activitypub\Activity $activity, int $actor_id, WP_Post $outbox_item ) {
    // Your code here.
    return $send_activity_to_followers;
}
add_filter( 'activitypub_send_activity_to_followers', 'my_activitypub_send_activity_to_followers_callback', 10, 4 );
```

## Parameters

- *`bool`* `$send_activity_to_followers` Whether to send the Activity to followers.
- *`Activitypub\Activity`* `$activity` The ActivityPub Activity.
- *`int`* `$actor_id` The actor ID.
- *`WP_Post`* `$outbox_item` The WordPress object.

## Files

- [includes/class-dispatcher.php:382](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L382)
```php
apply_filters( 'activitypub_send_activity_to_followers', $send, $activity, $outbox_item->post_author, $outbox_item )
```



[← All Hooks](Hooks)
