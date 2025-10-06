## Auto-generated Example

```php
/**
 * Callback function for the 'rest_api_init' action.
 *
 * @param $wp_rest_server $ 
 */
function my_rest_api_init_callback( $wp_rest_server = null ) {
    // Your code here.
}
add_action( 'rest_api_init', 'my_rest_api_init_callback' );
```

## Parameters

- `$wp_rest_server`

## Files

- [phpunit/includes/class-activitypub-testcase-cache-http.php:31](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/includes/class-activitypub-testcase-cache-http.php#L31)
```php
do_action( 'rest_api_init' )
```

- [phpunit/includes/class-test-rest-controller-testcase.php:31](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/includes/class-test-rest-controller-testcase.php#L31)
```php
do_action( 'rest_api_init', $wp_rest_server )
```

- [phpunit/tests/includes/rest/class-test-post-controller.php:39](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/rest/class-test-post-controller.php#L39)
```php
do_action( 'rest_api_init' )
```



[← All Hooks](Hooks)
