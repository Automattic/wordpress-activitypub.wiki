
Fires when a Create activity is received for an existing comment.

## Auto-generated Example

```php
add_filter(
   'activitypub_inbox_update',
    function(
        array $activity,
        int $user_id,
        Activitypub\Activity\Activity $activity_object
    ) {
        // Your code here.
        return $activity;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$activity` The activity-object.
- *`int`* `$user_id` The id of the local blog-user.
- *`Activitypub\Activity\Activity`* `$activity_object` The activity object.

## Files

- [includes/handler/class-create.php:67](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L67)
```php
\do_action( 'activitypub_inbox_update', $activity, $user_id, $activity_object )
```



[← All Hooks](Hooks)
