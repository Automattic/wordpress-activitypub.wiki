
ActivityPub inbox action.

## Auto-generated Example

```php
add_filter(
   'activitypub_inbox',
    'my_activitypub_inbox_callback',
    10,
    4
);

function my_activitypub_inbox_callback(
    array $data,
    int $user_id = null,
    string $type,
    Activitypub\Activity|\WP_Error $activity
) {
    // Your code here.
    return $data;
}
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/handler/class-announce.php:79](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L79)
```php
\do_action( 'activitypub_inbox', $object, $user_id, $type, $activity )
```

- [includes/rest/class-inbox-controller.php:170](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L170)
```php
\do_action( 'activitypub_inbox', $data, $actor->get__id(), $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:199](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L199)
```php
\do_action( 'activitypub_inbox', $data, $user->get__id(), $type, $activity )
```



[← All Hooks](Hooks)
