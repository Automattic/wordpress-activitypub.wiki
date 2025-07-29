
Filters whether to send an Activity to followers.

## Auto-generated Example

```php
add_filter(
   'activitypub_send_activity_to_followers',
    'my_activitypub_send_activity_to_followers_callback',
    10,
    4
);

function my_activitypub_send_activity_to_followers_callback(
    bool $send_activity_to_followers,
    Activitypub\Activity $activity,
    int $actor_id,
    WP_Post $outbox_item
) {
    // Your code here.
    return $send_activity_to_followers;
}
```

## Parameters

- *`bool`* `$send_activity_to_followers` Whether to send the Activity to followers.
- *`Activitypub\Activity`* `$activity` The ActivityPub Activity.
- *`int`* `$actor_id` The actor ID.
- *`WP_Post`* `$outbox_item` The WordPress object.

## Files

- [includes/class-dispatcher.php:382](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L382)
```php
apply_filters( 'activitypub_send_activity_to_followers', $send, $activity, $actor->get__id(), $outbox_item )
```



[← All Hooks](Hooks)
