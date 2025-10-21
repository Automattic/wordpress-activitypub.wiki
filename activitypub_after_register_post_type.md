
Fires after ActivityPub custom post types have been registered.

## Auto-generated Example

```php
/**
 * Fires after ActivityPub custom post types have been registered.
 * @return mixed The filtered value.
 */
function my_activitypub_after_register_post_type_callback() {
    // Your code here.
}
add_filter( 'activitypub_after_register_post_type', 'my_activitypub_after_register_post_type_callback' );
```

## Files

- [includes/class-post-types.php:449](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-post-types.php#L449)
```php
\do_action( 'activitypub_after_register_post_type' )
```



[← All Hooks](Hooks)
