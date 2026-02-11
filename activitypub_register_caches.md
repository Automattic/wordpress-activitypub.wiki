
Fires after all built-in cache handlers are registered.

Use this hook to register additional cache handlers.

## Auto-generated Example

```php
/**
 * Fires after all built-in cache handlers are registered.
 * 
 * Use this hook to register additional cache handlers.
 */
function my_activitypub_register_caches_callback() {
    // Your code here.
}
add_action( 'activitypub_register_caches', 'my_activitypub_register_caches_callback' );
```

## Files

- [includes/class-cache.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-cache.php#L74)
```php
\do_action( 'activitypub_register_caches' )
```



[← All Hooks](Hooks)
