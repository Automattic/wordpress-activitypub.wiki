## Auto-generated Example

```php
/**
 * Callback function for the 'jetpack_sync_comment_meta_whitelist' filter.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_jetpack_sync_comment_meta_whitelist_callback( array $array ) {
    // Your code here.
    return $array;
}
add_filter( 'jetpack_sync_comment_meta_whitelist', 'my_jetpack_sync_comment_meta_whitelist_callback' );
```

## Parameters

- *`array`* `$array`

## Files

- [phpunit/tests/integration/class-test-jetpack.php:244](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-jetpack.php#L244)
```php
apply_filters( 'jetpack_sync_comment_meta_whitelist', array() )
```

- [phpunit/tests/integration/class-test-jetpack.php:260](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-jetpack.php#L260)
```php
apply_filters( 'jetpack_sync_comment_meta_whitelist', array() )
```



[← All Hooks](Hooks)
