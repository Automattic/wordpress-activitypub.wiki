## Auto-generated Example

```php
/**
 * Callback function for the 'wp_stream_connectors' filter.
 *
 * @param mixed $initial_classes 
 * @return mixed The filtered value.
 */
function my_wp_stream_connectors_callback( $initial_classes ) {
    // Your code here.
    return $initial_classes;
}
add_filter( 'wp_stream_connectors', 'my_wp_stream_connectors_callback' );
```

## Parameters

- `$initial_classes`

## Files

- [phpunit/tests/integration/class-test-stream-connector.php:111](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-stream-connector.php#L111)
```php
apply_filters( 'wp_stream_connectors', $initial_classes )
```

- [phpunit/tests/integration/class-test-stream-connector.php:129](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-stream-connector.php#L129)
```php
apply_filters( 'wp_stream_connectors', $initial_classes )
```



[← All Hooks](Hooks)
