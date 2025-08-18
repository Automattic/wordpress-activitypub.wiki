# activitypub_rest_outbox_query


Filters WP_Query arguments when querying Outbox items via the REST API.

Enables adding extra arguments or setting defaults for an outbox collection request.

## Auto-generated Example

```php
/**
 * Filters WP_Query arguments when querying Outbox items via the REST API.
 * 
 * Enables adding extra arguments or setting defaults for an outbox collection request.
 *
 * @param array           $args 
 * @param WP_REST_Request $request 
 * @return array The filtered value.
 */
function my_activitypub_rest_outbox_query_callback( array $args, WP_REST_Request $request ) {
    // Your code here.
    return $args;
}
add_filter( 'activitypub_rest_outbox_query', 'my_activitypub_rest_outbox_query_callback', 10, 2 );
```

## Parameters

- *`array`* `$args` Array of arguments for WP_Query.
- *`WP_REST_Request`* `$request` The REST API request.

## Files

- [includes/rest/class-outbox-controller.php:166](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L166)
```php
\apply_filters( 'activitypub_rest_outbox_query', $args, $request )
```



[← All Hooks](Hooks)
