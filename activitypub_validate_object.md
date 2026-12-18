
Filter the ActivityPub object validation.

## Auto-generated Example

```php
/**
 * Filter the ActivityPub object validation.
 *
 * @param bool            $validate 
 * @param array           $param 
 * @param WP_REST_Request $request 
 * @param string          $key 
 * @return bool The filtered value.
 */
function my_activitypub_validate_object_callback( bool $validate, array $param, WP_REST_Request $request, string $key ) {
    // Your code here.
    return $validate;
}
add_filter( 'activitypub_validate_object', 'my_activitypub_validate_object_callback', 10, 4 );
```

## Parameters

- *`bool`* `$validate` The validation result.
- *`array`* `$param` The object data.
- *`WP_REST_Request`* `$request` The request object.
- *`string`* `$key` The key.

## Files

- [includes/rest/class-actors-inbox-controller.php:119](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L119)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```

- [includes/rest/class-inbox-controller.php:101](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L101)
```php
\apply_filters( 'activitypub_validate_object', true, $param, $request, $key )
```



[← All Hooks](Hooks)
