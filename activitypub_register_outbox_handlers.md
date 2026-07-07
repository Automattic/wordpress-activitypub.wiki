
Register additional outbox handlers.

## Auto-generated Example

```php
/**
 * Register additional outbox handlers.
 */
function my_activitypub_register_outbox_handlers_callback() {
    // Your code here.
}
add_action( 'activitypub_register_outbox_handlers', 'my_activitypub_register_outbox_handlers_callback' );
```

## Files

- [includes/class-handler.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-handler.php#L69)
```php
\do_action( 'activitypub_register_outbox_handlers' )
```



[← All Hooks](Hooks)
