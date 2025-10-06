## Auto-generated Example

```php
/**
 * Callback function for the 'wellknown_nodeinfo_data' filter.
 *
 * @param array $array 
 * @return array The filtered value.
 */
function my_wellknown_nodeinfo_data_callback( array $array ) {
    // Your code here.
    return $array;
}
add_filter( 'wellknown_nodeinfo_data', 'my_wellknown_nodeinfo_data_callback' );
```

## Parameters

- *`array`* `$array`

## Files

- [phpunit/tests/integration/class-test-nodeinfo.php:396](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-nodeinfo.php#L396)
```php
apply_filters( 'wellknown_nodeinfo_data', array() )
```



[← All Hooks](Hooks)
