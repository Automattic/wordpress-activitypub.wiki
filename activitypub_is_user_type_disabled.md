
Allow plugins to disable user types for ActivityPub.

## Auto-generated Example

```php
/**
 * Allow plugins to disable user types for ActivityPub.
 *
 * @param Activitypub\boolean $disabled 
 * @param string              $type 
 * @return Activitypub\boolean The filtered value.
 */
function my_activitypub_is_user_type_disabled_callback( Activitypub\boolean $disabled, string $type ) {
    // Your code here.
    return $disabled;
}
add_filter( 'activitypub_is_user_type_disabled', 'my_activitypub_is_user_type_disabled_callback', 10, 2 );
```

## Parameters

- *`Activitypub\boolean`* `$disabled` True if the user type is disabled, false otherwise.
- *`string`* `$type` The User-Type.

## Files

- [includes/functions-user.php:222](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-user.php#L222)
```php
\apply_filters( 'activitypub_is_user_type_disabled', $disabled, $type )
```



[← All Hooks](Hooks)
