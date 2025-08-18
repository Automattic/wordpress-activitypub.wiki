# activitypub_persist_inbox_object_types


Filters the object types to persist in the inbox.

## Auto-generated Example

```php
/**
 * Filters the object types to persist in the inbox.
 *
 * @param array $object_types 
 * @return array The filtered value.
 */
function my_activitypub_persist_inbox_object_types_callback( array $object_types ) {
    // Your code here.
    return $object_types;
}
add_filter( 'activitypub_persist_inbox_object_types', 'my_activitypub_persist_inbox_object_types_callback' );
```

## Parameters

- *`array`* `$object_types` The object types to persist in the inbox.

## Files

- [includes/handler/class-inbox.php:54](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-inbox.php#L54)
```php
\apply_filters( 'activitypub_persist_inbox_object_types', Base_Object::TYPES )
```



[← All Hooks](Hooks)
