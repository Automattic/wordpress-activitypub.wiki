
Filter the username before we do anything else.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_get_by_username',
    'my_activitypub_pre_get_by_username_callback',
    10,
    2
);

function my_activitypub_pre_get_by_username_callback(
    Activitypub\null $pre,
    string $username
) {
    // Your code here.
    return $pre;
}
```

## Parameters

- *`Activitypub\null`* `$pre` The pre-existing value.
- *`string`* `$username` The username.

## Files

- [includes/collection/class-actors.php:95](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-actors.php#L95)
```php
apply_filters( 'activitypub_pre_get_by_username', null, $username )
```



[← All Hooks](Hooks)
