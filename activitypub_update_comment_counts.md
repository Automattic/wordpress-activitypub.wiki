## Auto-generated Example

```php
/**
 * Callback function for the 'activitypub_update_comment_counts' filter.
 *
 * @param int $int 
 * @param int $int 
 * @return int The filtered value.
 */
function my_activitypub_update_comment_counts_callback( int $int, int $int ) {
    // Your code here.
    return $int;
}
add_filter( 'activitypub_update_comment_counts', 'my_activitypub_update_comment_counts_callback', 10, 2 );
```

## Parameters

- *`int`* `$int`
- *`int`* `$int`

## Files

- [phpunit/tests/includes/class-test-scheduler.php:385](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-scheduler.php#L385)
```php
\do_action( 'activitypub_update_comment_counts', 10, 0 )
```



[← All Hooks](Hooks)
