## Auto-generated Example

```php
/**
 * Callback function for the 'nodeinfo2_data' filter.
 *
 * @param array $string_list 
 * @return array The filtered value.
 */
function my_nodeinfo2_data_callback( array $string_list ) {
    // Your code here.
    return $string_list;
}
add_filter( 'nodeinfo2_data', 'my_nodeinfo2_data_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [phpunit/tests/integration/class-test-nodeinfo.php:392](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-nodeinfo.php#L392)
```php
apply_filters( 'nodeinfo2_data', array( 'protocols' => array() ) )
```



[← All Hooks](Hooks)
