## Auto-generated Example

```php
/**
 * Callback function for the 'activitypub_create_post_outbox_items' filter.
 *
 * @param int $int 
 * @param int $int 
 * @return int The filtered value.
 */
function my_activitypub_create_post_outbox_items_callback( int $int, int $int ) {
    // Your code here.
    return $int;
}
add_filter( 'activitypub_create_post_outbox_items', 'my_activitypub_create_post_outbox_items_callback', 10, 2 );
```

## Parameters

- *`int`* `$int`
- *`int`* `$int`

## Files

- [phpunit/tests/includes/class-test-scheduler.php:410](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-scheduler.php#L410)
```php
\do_action( 'activitypub_create_post_outbox_items', 10, 0 )
```

- [phpunit/tests/includes/class-test-scheduler.php:421](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-scheduler.php#L421)
```php
\do_action( 'activitypub_create_post_outbox_items', 1, 0 )
```

- [phpunit/tests/includes/class-test-scheduler.php:426](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-scheduler.php#L426)
```php
\do_action( 'activitypub_create_post_outbox_items', 100, 1000 )
```



[← All Hooks](Hooks)
