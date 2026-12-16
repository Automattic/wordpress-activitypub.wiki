
Filters the activity types.

## Auto-generated Example

```php
/**
 * Filters the activity types.
 *
 * @param array $types 
 * @return array The filtered value.
 */
function my_activitypub_activity_types_callback( array $types ) {
    // Your code here.
    return $types;
}
add_filter( 'activitypub_activity_types', 'my_activitypub_activity_types_callback' );
```

## Parameters

- *`array`* `$types` The activity types.

## Files

- [includes/functions-activity.php:583](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-activity.php#L583)
```php
\apply_filters( 'activitypub_activity_types', Activity::TYPES )
```



[← All Hooks](Hooks)
