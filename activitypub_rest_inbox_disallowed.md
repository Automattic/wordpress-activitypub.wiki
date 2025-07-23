
ActivityPub inbox disallowed activity.

## Auto-generated Example

```php
add_action(
    'activitypub_rest_inbox_disallowed',
    function (
        array $data,
        Activitypub\null $user_id,
        string $type,
        Activitypub\Activity|\WP_Error $activity
    ) {
        // Your code here
    },
    10,
    4
);
```

## Parameters

- *`array`* `$data` The data array.
- *`Activitypub\null`* `$user_id` The user ID.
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



[Hooks](Hooks)
