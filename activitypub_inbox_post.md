
Fires after the ActivityPub inbox has been created and sent to the client.

## Auto-generated Example

```php
/**
 * Fires after the ActivityPub inbox has been created and sent to the client.
 */
function my_activitypub_inbox_post_callback() {
    // Your code here.
}
add_action( 'activitypub_inbox_post', 'my_activitypub_inbox_post_callback' );
```

## Files

- [includes/rest/class-actors-inbox-controller.php:150](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L150)
```php
\do_action( 'activitypub_inbox_post' )
```



[← All Hooks](Hooks)
