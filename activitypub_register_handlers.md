
Register additional handlers.

## Auto-generated Example

```php
/**
 * Register additional handlers.
 */
function my_activitypub_register_handlers_callback() {
    // Your code here.
}
add_action( 'activitypub_register_handlers', 'my_activitypub_register_handlers_callback' );
```

## Files

- [includes/class-handler.php:50](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-handler.php#L50)
```php
\do_action( 'activitypub_register_handlers' )
```



[← All Hooks](Hooks)
