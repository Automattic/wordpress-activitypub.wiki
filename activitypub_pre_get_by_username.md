
Filter the username before we do anything else.

## Auto-generated Example

```php
/**
 * Filter the username before we do anything else.
 *
 * @param null   $pre 
 * @param string $username 
 * @return null The filtered value.
 */
function my_activitypub_pre_get_by_username_callback( null $pre, string $username ) {
    // Your code here.
    return $pre;
}
add_filter( 'activitypub_pre_get_by_username', 'my_activitypub_pre_get_by_username_callback', 10, 2 );
```

## Parameters

- *`null`* `$pre` The pre-existing value.
- *`string`* `$username` The username.

## Files

- [includes/collection/class-actors.php:103](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-actors.php#L103)
```php
\apply_filters( 'activitypub_pre_get_by_username', null, $username )
```



[← All Hooks](Hooks)
