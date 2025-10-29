
Register additional schedulers.

## Auto-generated Example

```php
/**
 * Register additional schedulers.
 * @return mixed The filtered value.
 */
function my_activitypub_register_schedulers_callback() {
    // Your code here.
}
add_filter( 'activitypub_register_schedulers', 'my_activitypub_register_schedulers_callback' );
```

## Files

- [includes/class-scheduler.php:87](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L87)
```php
\do_action( 'activitypub_register_schedulers' )
```



[← All Hooks](Hooks)
