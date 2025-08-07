
ActivityPub inbox disallowed activity.

## Auto-generated Example

```php
add_action(
   'activitypub_rest_inbox_disallowed',
    function(
        array $data,
        int $user_id = null,
        string $type,
        Activitypub\Activity|\WP_Error $activity
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-inbox-controller.php:151](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L151)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, null, $type, $activity )
```

- [includes/rest/class-inbox-controller.php:180](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L180)
```php
\do_action( 'activitypub_rest_inbox_disallowed', $data, $user_id, $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:180](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L180)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, $user_id, $type, $activity )
```



[← All Hooks](Hooks)
