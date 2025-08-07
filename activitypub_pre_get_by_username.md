
Filter the username before we do anything else.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_get_by_username',
    function(
        Activitypub\null $pre,
        string $username
    ) {
        // Your code here.
        return $pre;
    },
    10,
    2
);
```

## Parameters

- *`Activitypub\null`* `$pre` The pre-existing value.
- *`string`* `$username` The username.

## Files

- [includes/collection/class-actors.php:96](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-actors.php#L96)
```php
apply_filters( 'activitypub_pre_get_by_username', null, $username )
```



[← All Hooks](Hooks)
