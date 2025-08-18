# activitypub_activity_object_types


Filters the activity object types.

## Auto-generated Example

```php
/**
 * Filters the activity object types.
 *
 * @param array $types 
 * @return array The filtered value.
 */
function my_activitypub_activity_object_types_callback( array $types ) {
    // Your code here.
    return $types;
}
add_filter( 'activitypub_activity_object_types', 'my_activitypub_activity_object_types_callback' );
```

## Parameters

- *`array`* `$types` The activity object types.

## Files

- [includes/functions.php:1642](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1642)
```php
\apply_filters( 'activitypub_activity_object_types', Base_Object::TYPES )
```



[← All Hooks](Hooks)
