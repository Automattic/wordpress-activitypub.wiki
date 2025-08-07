
Filters the activity types to persist in the inbox.

## Auto-generated Example

```php
add_filter(
   'activitypub_persist_inbox_activity_types',
    function( array $activity_types ) {
        // Your code here.
        return $activity_types;
    }
);
```

## Parameters

- *`array`* `$activity_types` The activity types to persist in the inbox.

## Files

- [includes/handler/class-inbox.php:42](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-inbox.php#L42)
```php
\apply_filters( 'activitypub_persist_inbox_activity_types', array( 'Create', 'Update' ) )
```



[← All Hooks](Hooks)
