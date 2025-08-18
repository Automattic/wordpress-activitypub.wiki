# activitypub_post_follow_form


Action to add custom content after the follow form.

## Auto-generated Example

```php
/**
 * Action to add custom content after the follow form.
 */
function my_activitypub_post_follow_form_callback() {
    // Your code here.
}
add_action( 'activitypub_post_follow_form', 'my_activitypub_post_follow_form_callback' );
```

## Files

- [templates/following-list.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/following-list.php#L73)
```php
do_action( 'activitypub_post_follow_form' )
```



[← All Hooks](Hooks)
