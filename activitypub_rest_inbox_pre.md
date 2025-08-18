# activitypub_rest_inbox_pre


Fires before the ActivityPub inbox is created and sent to the client.

## Auto-generated Example

```php
/**
 * Fires before the ActivityPub inbox is created and sent to the client.
 * @return mixed The filtered value.
 */
function my_activitypub_rest_inbox_pre_callback() {
    // Your code here.
}
add_filter( 'activitypub_rest_inbox_pre', 'my_activitypub_rest_inbox_pre_callback' );
```

## Files

- [includes/rest/class-actors-inbox-controller.php:121](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L121)
```php
\do_action( 'activitypub_rest_inbox_pre' )
```



[← All Hooks](Hooks)
