
Action triggered after the ActivityPub inbox has been created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered after the ActivityPub inbox has been created and sent to the client.
 *
 * @param WP_REST_Request $request 
 */
function my_activitypub_rest_inbox_post_callback( WP_REST_Request $request ) {
    // Your code here.
}
add_action( 'activitypub_rest_inbox_post', 'my_activitypub_rest_inbox_post_callback' );
```

## Parameters

- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-actors-inbox-controller.php:257](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L257)
```php
\do_action( 'activitypub_rest_inbox_post', $request )
```



[← All Hooks](Hooks)
