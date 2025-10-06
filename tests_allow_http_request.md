
Allow HTTP requests to be made.

## Auto-generated Example

```php
/**
 * Allow HTTP requests to be made.
 *
 * @param bool   $allow 
 * @param array  $args 
 * @param string $url 
 * @return bool The filtered value.
 */
function my_tests_allow_http_request_callback( bool $allow, array $args, string $url ) {
    // Your code here.
    return $allow;
}
add_filter( 'tests_allow_http_request', 'my_tests_allow_http_request_callback', 10, 3 );
```

## Parameters

- *`bool`* `$allow` Whether to allow the HTTP request.
- *`array`* `$args` Request arguments.
- *`string`* `$url` The request URL.

## Files

- [phpunit/bootstrap.php:58](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/bootstrap.php#L58)
```php
apply_filters( 'tests_allow_http_request', false, $args, $url )
```



[← All Hooks](Hooks)
