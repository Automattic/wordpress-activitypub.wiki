
Fires after ActivityPub custom post types have been registered.

## Auto-generated Example

```php
add_filter(
   'activitypub_after_register_post_type',
    'my_activitypub_after_register_post_type_callback'
);

function my_activitypub_after_register_post_type_callback() {
    // Your code here.
}
```

## Files

- [includes/class-activitypub.php:669](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-activitypub.php#L669)
```php
\do_action( 'activitypub_after_register_post_type' )
```



[← All Hooks](Hooks)
