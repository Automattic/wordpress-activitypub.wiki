# activitypub_rest_outbox_array


Filter the ActivityPub outbox array.

## Auto-generated Example

```php
/**
 * Filter the ActivityPub outbox array.
 *
 * @param array           $response 
 * @param WP_REST_Request $request 
 * @return array The filtered value.
 */
function my_activitypub_rest_outbox_array_callback( array $response, WP_REST_Request $request ) {
    // Your code here.
    return $response;
}
add_filter( 'activitypub_rest_outbox_array', 'my_activitypub_rest_outbox_array_callback', 10, 2 );
```

## Parameters

- *`array`* `$response` The ActivityPub outbox array.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-outbox-controller.php:211](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L211)
```php
\apply_filters( 'activitypub_rest_outbox_array', $response, $request )
```



[← All Hooks](Hooks)
