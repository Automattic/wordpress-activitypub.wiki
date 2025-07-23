
ActivityPub inbox action.

## Auto-generated Example

```php
add_filter(
    'activitypub_inbox',
    function (
        array $object,
        int $user_id,
        string $type,
        Activitypub\Activity\Activity $activity = null
    ) {
        // Your code here
        return $object;
    },
    10,
    4
);
```

## Parameters

- *`array`* `$object` The object.
- *`int`* `$user_id` The id of the local blog-user.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity\Activity|null`* `$activity` The activity object.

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



[Hooks](Hooks)
