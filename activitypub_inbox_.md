
ActivityPub inbox action for specific activity types.

## Auto-generated Example

```php
add_filter(
   'activitypub_inbox_',
    function(
        array $data,
        int $user_id = null,
        Activitypub\Activity|\WP_Error $activity
    ) {
        // Your code here.
        return $data;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-inbox-controller.php:201](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L201)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:199](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L199)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity )
```



[← All Hooks](Hooks)
