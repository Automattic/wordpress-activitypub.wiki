## Auto-generated Example

```php
/**
 * Callback function for the 'rest_activitypub_outbox_activity_types' filter.
 *
 * @param mixed $self::ACTIVITY_TYPES 
 * @return mixed The filtered value.
 */
function my_rest_activitypub_outbox_activity_types_callback( self::ACTIVITY_TYPES ) {
    // Your code here.
    return self::ACTIVITY_TYPES;
}
add_filter( 'rest_activitypub_outbox_activity_types', 'my_rest_activitypub_outbox_activity_types_callback' );
```

## Parameters

- `self::ACTIVITY_TYPES`

## Files

- [includes/collection/class-outbox.php:487](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-outbox.php#L487)
```php
\apply_filters( 'rest_activitypub_outbox_activity_types', self::ACTIVITY_TYPES )
```



[← All Hooks](Hooks)
