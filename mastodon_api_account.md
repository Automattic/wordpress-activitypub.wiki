## Auto-generated Example

```php
/**
 * Callback function for the 'mastodon_api_account' filter.
 *
 * @param array $array 
 * @param int   $username_example_org 
 * @return array The filtered value.
 */
function my_mastodon_api_account_callback( array $array, int $username_example_org ) {
    // Your code here.
    return $array;
}
add_filter( 'mastodon_api_account', 'my_mastodon_api_account_callback', 10, 2 );
```

## Parameters

- *`array`* `$array` Other variable names: `$account`
- *`int`* `$username_example_org` Other variable names: `$int`

## Files

- [phpunit/tests/integration/class-test-enable-mastodon-apps.php:103](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-enable-mastodon-apps.php#L103)
```php
apply_filters( 'mastodon_api_account', array(), 'username@example.org' )
```

- [phpunit/tests/integration/class-test-enable-mastodon-apps.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-enable-mastodon-apps.php#L128)
```php
apply_filters( 'mastodon_api_account', $account, 1 )
```



[← All Hooks](Hooks)
