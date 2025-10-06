## Auto-generated Example

```php
/**
 * Callback function for the 'http_response' filter.
 *
 * @param mixed $response 
 * @param mixed $parsed_args 
 * @param string $url 
 * @return mixed The filtered value.
 */
function my_http_response_callback( $response, $parsed_args, string $url ) {
    // Your code here.
    return $response;
}
add_filter( 'http_response', 'my_http_response_callback', 10, 3 );
```

## Parameters

- `$response`
- `$parsed_args` Other variable names: `$args`
- *`string`* `$url`

## Files

- [phpunit/tests/includes/class-test-signature.php:472](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-signature.php#L472)
```php
apply_filters( 'http_response', $response, $parsed_args, $url )
```

- [phpunit/tests/includes/class-test-signature.php:748](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-signature.php#L748)
```php
\apply_filters( 'http_response', $response, $args, $url )
```



[← All Hooks](Hooks)
