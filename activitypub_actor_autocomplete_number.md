
Filters the maximum number of actors returned by the autocomplete endpoint.

## Auto-generated Example

```php
/**
 * Filters the maximum number of actors returned by the autocomplete endpoint.
 *
 * @param int             $number 
 * @param WP_REST_Request $request 
 * @return int The filtered value.
 */
function my_activitypub_actor_autocomplete_number_callback( int $number, WP_REST_Request $request ) {
    // Your code here.
    return $number;
}
add_filter( 'activitypub_actor_autocomplete_number', 'my_activitypub_actor_autocomplete_number_callback', 10, 2 );
```

## Parameters

- *`int`* `$number` The maximum number of actors. Default 10.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-actor-autocomplete-controller.php:111](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actor-autocomplete-controller.php#L111)
```php
\apply_filters( 'activitypub_actor_autocomplete_number', 10, $request )
```



[← All Hooks](Hooks)
