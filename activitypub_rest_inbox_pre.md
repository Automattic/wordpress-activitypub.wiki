
Action triggered prior to the ActivityPub inbox being created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered prior to the ActivityPub inbox being created and sent to the client.
 *
 * @param WP_REST_Request $request 
 */
function my_activitypub_rest_inbox_pre_callback( WP_REST_Request $request ) {
    // Your code here.
}
add_action( 'activitypub_rest_inbox_pre', 'my_activitypub_rest_inbox_pre_callback' );
```

## Parameters

- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-actors-inbox-controller.php:164](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L164)
```php
\do_action( 'activitypub_rest_inbox_pre', $request )
```



[← All Hooks](Hooks)
