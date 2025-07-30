
Filters the activity object types.

## Auto-generated Example

```php
function my_activitypub_activity_object_types_callback( array $types ) {
    // Your code here.
    return $types;
}
add_filter( 'activitypub_activity_object_types', 'my_activitypub_activity_object_types_callback' );
```

## Parameters

- *`array`* `$types` The activity object types.

## Files

- [includes/functions.php:1634](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1634)
```php
\apply_filters( 'activitypub_activity_object_types', Base_Object::TYPES )
```



[← All Hooks](Hooks)
