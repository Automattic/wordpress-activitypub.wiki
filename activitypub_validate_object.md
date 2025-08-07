
Filter the ActivityPub object validation.

## Auto-generated Example

```php
add_filter(
   'activitypub_validate_object',
    function(
        bool $validate,
        array $param,
        object $request,
        string $key
    ) {
        // Your code here.
        return $validate;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$validate` The validation result.
- *`array`* `$param` The object data.
- *`object`* `$request` The request object.
- *`string`* `$key` The key.

## Files

- [includes/rest/class-inbox-controller.php:83](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L83)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```

- [includes/rest/class-actors-inbox-controller.php:99](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L99)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```



[← All Hooks](Hooks)
