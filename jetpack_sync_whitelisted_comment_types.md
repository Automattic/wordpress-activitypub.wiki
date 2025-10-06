## Auto-generated Example

```php
/**
 * Callback function for the 'jetpack_sync_whitelisted_comment_types' filter.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_jetpack_sync_whitelisted_comment_types_callback( array $array ) {
    // Your code here.
    return $array;
}
add_filter( 'jetpack_sync_whitelisted_comment_types', 'my_jetpack_sync_whitelisted_comment_types_callback' );
```

## Parameters

- *`array`* `$array`

## Files

- [phpunit/tests/integration/class-test-jetpack.php:248](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-jetpack.php#L248)
```php
apply_filters( 'jetpack_sync_whitelisted_comment_types', array() )
```



[← All Hooks](Hooks)
