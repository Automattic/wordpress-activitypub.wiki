## Auto-generated Example

```php
/**
 * Callback function for the 'site_status_tests' filter.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_site_status_tests_callback( array $array ) {
    // Your code here.
    return $array;
}
add_filter( 'site_status_tests', 'my_site_status_tests_callback' );
```

## Parameters

- *`array`* `$array` Other variable names: `$string_list`

## Files

- [phpunit/tests/integration/class-test-yoast-seo.php:36](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-yoast-seo.php#L36)
```php
\apply_filters( 'site_status_tests', array() )
```

- [phpunit/tests/integration/class-test-yoast-seo.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-yoast-seo.php#L60)
```php
\apply_filters( 'site_status_tests', array( 'direct' => array() ) )
```



[← All Hooks](Hooks)
