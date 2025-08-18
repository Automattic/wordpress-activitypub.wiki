# activitypub_validate_object


Filter the ActivityPub object validation.

## Auto-generated Example

```php
/**
 * Filter the ActivityPub object validation.
 *
 * @param bool   $validate 
 * @param array  $param 
 * @param object $request 
 * @param string $key 
 * @return bool The filtered value.
 */
function my_activitypub_validate_object_callback( bool $validate, array $param, object $request, string $key ) {
    // Your code here.
    return $validate;
}
add_filter( 'activitypub_validate_object', 'my_activitypub_validate_object_callback', 10, 4 );
```

## Parameters

- *`bool`* `$validate` The validation result.
- *`array`* `$param` The object data.
- *`object`* `$request` The request object.
- *`string`* `$key` The key.

## Files

- [includes/rest/class-actors-inbox-controller.php:99](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L99)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```

- [includes/rest/class-inbox-controller.php:83](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L83)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```



[← All Hooks](Hooks)
