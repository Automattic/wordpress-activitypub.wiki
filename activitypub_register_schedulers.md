# activitypub_register_schedulers


Register additional schedulers.

## Auto-generated Example

```php
/**
 * Register additional schedulers.
 */
function my_activitypub_register_schedulers_callback() {
    // Your code here.
}
add_action( 'activitypub_register_schedulers', 'my_activitypub_register_schedulers_callback' );
```

## Files

- [includes/class-scheduler.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L73)
```php
do_action( 'activitypub_register_schedulers' )
```



[← All Hooks](Hooks)
