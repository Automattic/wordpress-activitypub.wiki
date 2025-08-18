# activitypub_rest_inbox_array


Filters the ActivityPub inbox data before it is sent to the client.

## Auto-generated Example

```php
/**
 * Filters the ActivityPub inbox data before it is sent to the client.
 *
 * @param array $response 
 * @return array The filtered value.
 */
function my_activitypub_rest_inbox_array_callback( array $response ) {
    // Your code here.
    return $response;
}
add_filter( 'activitypub_rest_inbox_array', 'my_activitypub_rest_inbox_array_callback' );
```

## Parameters

- *`array`* `$response` The ActivityPub inbox array.

## Files

- [includes/rest/class-actors-inbox-controller.php:137](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L137)
```php
\apply_filters( 'activitypub_rest_inbox_array', $response )
```



[← All Hooks](Hooks)
