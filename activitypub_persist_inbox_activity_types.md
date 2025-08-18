# activitypub_persist_inbox_activity_types


Filters the activity types to persist in the inbox.

## Auto-generated Example

```php
/**
 * Filters the activity types to persist in the inbox.
 *
 * @param array $activity_types 
 * @return array The filtered value.
 */
function my_activitypub_persist_inbox_activity_types_callback( array $activity_types ) {
    // Your code here.
    return $activity_types;
}
add_filter( 'activitypub_persist_inbox_activity_types', 'my_activitypub_persist_inbox_activity_types_callback' );
```

## Parameters

- *`array`* `$activity_types` The activity types to persist in the inbox.

## Files

- [includes/handler/class-inbox.php:42](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-inbox.php#L42)
```php
\apply_filters( 'activitypub_persist_inbox_activity_types', array( 'Create', 'Update' ) )
```



[← All Hooks](Hooks)
