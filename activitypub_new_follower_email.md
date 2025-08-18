# activitypub_new_follower_email


Fires at the bottom of the new follower email.

## Auto-generated Example

```php
/**
 * Fires at the bottom of the new follower email.
 *
 * @param array $args 
 */
function my_activitypub_new_follower_email_callback( array $args ) {
    // Your code here.
}
add_action( 'activitypub_new_follower_email', 'my_activitypub_new_follower_email_callback' );
```

## Parameters

- *`array`* `$args` The actor that followed the blog.

## Files

- [templates/emails/new-follower.php:156](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/emails/new-follower.php#L156)
```php
do_action( 'activitypub_new_follower_email', $args )
```



[← All Hooks](Hooks)
