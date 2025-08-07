
Fires after an inbox item has been handled.

## Auto-generated Example

```php
add_filter(
   'activitypub_handled_inbox',
    function(
        array $data,
        int $user_id,
        WP_Error|int $id,
        Activitypub\Activity|\WP_Error $activity
    ) {
        // Your code here.
        return $data;
    },
    10,
    4
);
```

## Parameters

- *`array`* `$data` The data array.
- *`int`* `$user_id` The ID of the local blog user.
- *`WP_Error|int`* `$id` The ID of the inbox item.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/handler/class-inbox.php:71](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-inbox.php#L71)
```php
\do_action( 'activitypub_handled_inbox', $data, $user_id, $id, $activity )
```



[← All Hooks](Hooks)
