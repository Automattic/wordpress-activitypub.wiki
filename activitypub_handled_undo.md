
Fires after an "Undo" activity has been handled.

## Auto-generated Example

```php
add_action(
   'activitypub_handled_undo',
    function(
        array $activity,
        int $user_id = null,
        Activitypub\mixed $state
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`array`* `$activity` The JSON "Undo" Activity.
- *`int|null`* `$user_id` The ID of the user who initiated the "Undo" activity otherwise null.
- *`Activitypub\mixed`* `$state` The state of the "Undo" activity.

## Files

- [includes/handler/class-undo.php:85](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-undo.php#L85)
```php
do_action( 'activitypub_handled_undo', $activity, $user_id, $state )
```



[← All Hooks](Hooks)
