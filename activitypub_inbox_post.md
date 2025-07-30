
Fires after the ActivityPub inbox has been created and sent to the client.

## Auto-generated Example

```php
function my_activitypub_inbox_post_callback() {
    // Your code here.
}
add_filter( 'activitypub_inbox_post', 'my_activitypub_inbox_post_callback' );
```

## Files

- [includes/rest/class-actors-inbox-controller.php:151](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L151)
```php
\do_action( 'activitypub_inbox_post' )
```



[← All Hooks](Hooks)
