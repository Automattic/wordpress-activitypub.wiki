
Register additional handlers.

## Auto-generated Example

```php
add_action(
   'activitypub_register_handlers',
    'my_activitypub_register_handlers_callback'
);

function my_activitypub_register_handlers_callback() {
    // Your code here.
}
```

## Files

- [includes/class-handler.php:52](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-handler.php#L52)
```php
do_action( 'activitypub_register_handlers' )
```



[← All Hooks](Hooks)
