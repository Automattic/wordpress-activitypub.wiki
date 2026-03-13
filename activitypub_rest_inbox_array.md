
Filter the ActivityPub inbox array.

## Auto-generated Example

```php
/**
 * Filter the ActivityPub inbox array.
 *
 * @param array           $response 
 * @param WP_REST_Request $request 
 * @return array The filtered value.
 */
function my_activitypub_rest_inbox_array_callback( array $response, WP_REST_Request $request ) {
    // Your code here.
    return $response;
}
add_filter( 'activitypub_rest_inbox_array', 'my_activitypub_rest_inbox_array_callback', 10, 2 );
```

## Parameters

- *`array`* `$response` The ActivityPub inbox array.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-actors-inbox-controller.php:219](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L219)
```php
\apply_filters( 'activitypub_rest_inbox_array', $response, $request )
```



[← All Hooks](Hooks)
