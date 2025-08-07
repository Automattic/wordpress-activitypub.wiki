
Allow plugins to disable user types for ActivityPub.

## Auto-generated Example

```php
add_filter(
   'activitypub_is_user_type_disabled',
    function(
        Activitypub\boolean $disabled,
        string $type
    ) {
        // Your code here.
        return $disabled;
    },
    10,
    2
);
```

## Parameters

- *`Activitypub\boolean`* `$disabled` True if the user type is disabled, false otherwise.
- *`string`* `$type` The User-Type.

## Files

- [includes/functions.php:457](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L457)
```php
apply_filters( 'activitypub_is_user_type_disabled', $disabled, $type )
```



[← All Hooks](Hooks)
