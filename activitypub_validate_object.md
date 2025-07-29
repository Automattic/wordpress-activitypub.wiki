
Filter the ActivityPub object validation.

## Auto-generated Example

```php
add_filter(
   'activitypub_validate_object',
    'my_activitypub_validate_object_callback',
    10,
    4
);

function my_activitypub_validate_object_callback(
    bool $validate,
    array $param,
    object $request,
    string $key
) {
    // Your code here.
    return $validate;
}
```

## Parameters

- *`bool`* `$validate` The validation result.
- *`array`* `$param` The object data.
- *`object`* `$request` The request object.
- *`string`* `$key` The key.

## Files

- [includes/rest/class-inbox-controller.php:81](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L81)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```

- [includes/rest/class-actors-inbox-controller.php:98](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L98)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```



[← All Hooks](Hooks)
