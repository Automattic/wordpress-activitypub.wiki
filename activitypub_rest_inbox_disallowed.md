
ActivityPub inbox disallowed activity.

## Auto-generated Example

```php
add_action(
   'activitypub_rest_inbox_disallowed',
    'my_activitypub_rest_inbox_disallowed_callback',
    10,
    4
);

function my_activitypub_rest_inbox_disallowed_callback(
    array $data,
    int $user_id = null,
    string $type,
    Activitypub\Activity|\WP_Error $activity
) {
    // Your code here.
}
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-inbox-controller.php:147](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L147)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, null, $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:189](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L189)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, $user->get__id(), $type, $activity )
```



[← All Hooks](Hooks)
