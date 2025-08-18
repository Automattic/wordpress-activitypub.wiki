# activitypub_rest_outbox_post


Action triggered after the ActivityPub profile has been created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered after the ActivityPub profile has been created and sent to the client.
 *
 * @param WP_REST_Request $request 
 * @return WP_REST_Request The filtered value.
 */
function my_activitypub_rest_outbox_post_callback( WP_REST_Request $request ) {
    // Your code here.
    return $request;
}
add_filter( 'activitypub_rest_outbox_post', 'my_activitypub_rest_outbox_post_callback' );
```

## Parameters

- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-outbox-controller.php:220](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L220)
```php
\do_action( 'activitypub_rest_outbox_post', $request )
```



[← All Hooks](Hooks)
