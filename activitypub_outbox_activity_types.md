
Filters the activity types included in the outbox collection.

## Auto-generated Example

```php
/**
 * Filters the activity types included in the outbox collection.
 *
 * @param Activitypub\string[] $activity_types 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_outbox_activity_types_callback( Activitypub\string[] $activity_types ) {
    // Your code here.
    return $activity_types;
}
add_filter( 'activitypub_outbox_activity_types', 'my_activitypub_outbox_activity_types_callback' );
```

## Parameters

- *`Activitypub\string[]`* `$activity_types` The activity types.

## Files

- [includes/rest/class-outbox-controller.php:165](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L165)
```php
\apply_filters( 'activitypub_outbox_activity_types', self::PUBLIC_ACTIVITY_TYPES )
```



[← All Hooks](Hooks)
