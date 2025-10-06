## Auto-generated Example

```php
/**
 * Callback function for the 'plugins_loaded' filter.
 * @return mixed The filtered value.
 */
function my_plugins_loaded_callback() {
    // Your code here.
}
add_filter( 'plugins_loaded', 'my_plugins_loaded_callback' );
```

## Files

- [phpunit/tests/integration/class-test-seriously-simple-podcasting.php:26](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-seriously-simple-podcasting.php#L26)
```php
\do_action( 'plugins_loaded' )
```



[← All Hooks](Hooks)
