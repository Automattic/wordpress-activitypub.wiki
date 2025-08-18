# activitypub_inbox_post


Fires after the ActivityPub inbox has been created and sent to the client.

## Auto-generated Example

```php
/**
 * Fires after the ActivityPub inbox has been created and sent to the client.
 * @return mixed The filtered value.
 */
function my_activitypub_inbox_post_callback() {
    // Your code here.
}
add_filter( 'activitypub_inbox_post', 'my_activitypub_inbox_post_callback' );
```

## Files

- [includes/rest/class-actors-inbox-controller.php:147](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L147)
```php
\do_action( 'activitypub_inbox_post' )
```



[← All Hooks](Hooks)
