## Auto-generated Example

```php
/**
 * Callback function for the 'jetpack_sync_post_meta_whitelist' filter.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_jetpack_sync_post_meta_whitelist_callback( array $array ) {
    // Your code here.
    return $array;
}
add_filter( 'jetpack_sync_post_meta_whitelist', 'my_jetpack_sync_post_meta_whitelist_callback' );
```

## Parameters

- *`array`* `$array`

## Files

- [phpunit/tests/integration/class-test-jetpack.php:239](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-jetpack.php#L239)
```php
apply_filters( 'jetpack_sync_post_meta_whitelist', array() )
```

- [phpunit/tests/integration/class-test-jetpack.php:256](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-jetpack.php#L256)
```php
apply_filters( 'jetpack_sync_post_meta_whitelist', array() )
```



[← All Hooks](Hooks)
