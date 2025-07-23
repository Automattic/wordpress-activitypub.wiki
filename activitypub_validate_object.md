
Filter the ActivityPub object validation.

## Auto-generated Example

```php
add_filter(
    'activitypub_validate_object',
    function (
        bool $validate,
        array $param,
        Activitypub\object $request,
        string $key
    ) {
        // Your code here
        return $validate;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$validate` The validation result.
- *`array`* `$param` The object data.
- *`Activitypub\object`* `$request` The request object.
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



[Hooks](Hooks)
