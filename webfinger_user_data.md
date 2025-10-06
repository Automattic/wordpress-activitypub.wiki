## Auto-generated Example

```php
/**
 * Callback function for the 'webfinger_user_data' filter.
 *
 * @param mixed $initial_jrd 
 * @param mixed $uri 
 * @param mixed $user 
 * @return mixed The filtered value.
 */
function my_webfinger_user_data_callback( $initial_jrd, $uri, $user ) {
    // Your code here.
    return $initial_jrd;
}
add_filter( 'webfinger_user_data', 'my_webfinger_user_data_callback', 10, 3 );
```

## Parameters

- `$initial_jrd`
- `$uri`
- `$user`

## Files

- [phpunit/tests/integration/class-test-webfinger.php:350](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-webfinger.php#L350)
```php
apply_filters( 'webfinger_user_data', $initial_jrd, $uri, $user )
```



[← All Hooks](Hooks)
