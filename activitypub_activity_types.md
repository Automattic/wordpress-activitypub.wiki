
Filters the activity types.

## Auto-generated Example

```php
add_filter(
   'activitypub_activity_types',
    'my_activitypub_activity_types_callback'
);

function my_activitypub_activity_types_callback( array $types ) {
    // Your code here.
    return $types;
}
```

## Parameters

- *`array`* `$types` The activity types.

## Files

- [includes/functions.php:1614](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1614)
```php
apply_filters( 'activitypub_activity_types', Activity::TYPES )
```



[← All Hooks](Hooks)
