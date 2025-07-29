
ActivityPub inbox action for specific activity types.

## Auto-generated Example

```php
add_filter(
   'activitypub_inbox_',
    'my_activitypub_inbox__callback',
    10,
    3
);

function my_activitypub_inbox__callback(
    array $data,
    int $user_id = null,
    Activitypub\Activity|\WP_Error $activity
) {
    // Your code here.
    return $data;
}
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-inbox-controller.php:179](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L179)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $actor->get__id(), $activity )
```

- [includes/rest/class-actors-inbox-controller.php:208](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L208)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user->get__id(), $activity )
```



[← All Hooks](Hooks)
