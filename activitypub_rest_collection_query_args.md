
Filters the query arguments carried into a collection's id and page links.

Arguments that are not listed are dropped, so a parameter the collection does not know
about cannot change where one of its links resolves.

## Auto-generated Example

```php
/**
 * Filters the query arguments carried into a collection's id and page links.
 * 
 * Arguments that are not listed are dropped, so a parameter the collection does not know
 * about cannot change where one of its links resolves.
 *
 * @param Activitypub\string[] $allowed 
 * @param WP_REST_Request      $request 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_rest_collection_query_args_callback( Activitypub\string[] $allowed, WP_REST_Request $request ) {
    // Your code here.
    return $allowed;
}
add_filter( 'activitypub_rest_collection_query_args', 'my_activitypub_rest_collection_query_args_callback', 10, 2 );
```

## Parameters

- *`Activitypub\string[]`* `$allowed` The query argument names to carry over.
- *`WP_REST_Request`* `$request` The collection request.

## Files

- [includes/rest/trait-collection.php:147](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/trait-collection.php#L147)
```php
\apply_filters( 'activitypub_rest_collection_query_args', $allowed, $request )
```



[← All Hooks](Hooks)
