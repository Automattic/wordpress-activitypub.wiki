
Allow plugins to enable/disable users for ActivityPub.

## Auto-generated Example

```php
add_filter(
   'activitypub_user_can_activitypub',
    function(
        Activitypub\boolean $enabled,
        int $user_id
    ) {
        // Your code here.
        return $enabled;
    },
    10,
    2
);
```

## Parameters

- *`Activitypub\boolean`* `$enabled` True if the user is enabled, false otherwise.
- *`int`* `$user_id` The user ID.

## Files

- [includes/functions.php:387](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L387)
```php
apply_filters( 'activitypub_user_can_activitypub', $enabled, $user_id )
```



[← All Hooks](Hooks)
