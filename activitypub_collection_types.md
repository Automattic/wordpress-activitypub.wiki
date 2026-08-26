
Filters the collection types.

## Auto-generated Example

```php
/**
 * Filters the collection types.
 *
 * @param array $types 
 * @return array The filtered value.
 */
function my_activitypub_collection_types_callback( array $types ) {
    // Your code here.
    return $types;
}
add_filter( 'activitypub_collection_types', 'my_activitypub_collection_types_callback' );
```

## Parameters

- *`array`* `$types` The collection types.

## Files

- [includes/functions-activity.php:473](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-activity.php#L473)
```php
\apply_filters( 'activitypub_collection_types', array( 'Collection', 'OrderedCollection', 'CollectionPage', 'OrderedCollectionPage' ) )
```



[← All Hooks](Hooks)
