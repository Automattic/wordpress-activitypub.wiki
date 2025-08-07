
Filters the activity types.

## Auto-generated Example

```php
add_filter(
   'activitypub_activity_types',
    function( array $types ) {
        // Your code here.
        return $types;
    }
);
```

## Parameters

- *`array`* `$types` The activity types.

## Files

- [includes/functions.php:1622](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1622)
```php
apply_filters( 'activitypub_activity_types', Activity::TYPES )
```



[← All Hooks](Hooks)
