
Filters whether to send an Activity to followers.

## Auto-generated Example

```php
add_filter(
   'activitypub_send_activity_to_followers',
    function(
        bool $send_activity_to_followers,
        Activitypub\Activity $activity,
        int $actor_id,
        WP_Post $outbox_item
    ) {
        // Your code here.
        return $send_activity_to_followers;
    },
    10,
    4
);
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
