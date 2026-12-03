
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

- [includes/functions-activity.php:587](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-activity.php#L587)
```php
\apply_filters( 'activitypub_activity_object_types', Base_Object::TYPES )
```



[← All Hooks](Hooks)
