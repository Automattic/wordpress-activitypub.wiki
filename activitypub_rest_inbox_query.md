
Filters WP_Query arguments when querying Inbox items via the REST API.

Enables adding extra arguments or setting defaults for an inbox collection request.

## Auto-generated Example

```php
/**
 * Filters WP_Query arguments when querying Inbox items via the REST API.
 * 
 * Enables adding extra arguments or setting defaults for an inbox collection request.
 *
 * @param array           $args 
 * @param WP_REST_Request $request 
 * @return array The filtered value.
 */
function my_activitypub_rest_inbox_query_callback( array $args, WP_REST_Request $request ) {
    // Your code here.
    return $args;
}
add_filter( 'activitypub_rest_inbox_query', 'my_activitypub_rest_inbox_query_callback', 10, 2 );
```

## Parameters

- *`array`* `$args` Array of arguments for WP_Query.
- *`WP_REST_Request`* `$request` The REST API request.

## Files

- [includes/rest/class-actors-inbox-controller.php:302](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L302)
```php
\apply_filters( 'activitypub_rest_inbox_query', $args, $request )
```



[← All Hooks](Hooks)
