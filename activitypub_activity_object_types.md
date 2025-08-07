
Filters the activity object types.

## Auto-generated Example

```php
add_filter(
   'activitypub_activity_object_types',
    function( array $types ) {
        // Your code here.
        return $types;
    }
);
```

## Parameters

- *`array`* `$types` The activity object types.

## Files

- [includes/functions.php:1642](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1642)
```php
\apply_filters( 'activitypub_activity_object_types', Base_Object::TYPES )
```



[← All Hooks](Hooks)
