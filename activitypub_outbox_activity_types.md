
Filters the list of activity types to include in the outbox.

## Auto-generated Example

```php
/**
 * Filters the list of activity types to include in the outbox.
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

- *`Activitypub\string[]`* `$activity_types` The list of activity types.

## Files

- [includes/rest/class-outbox-controller.php:155](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L155)
```php
\apply_filters( 'activitypub_outbox_activity_types', array( 'Announce', 'Create', 'Like', 'Update' ) )
```



[← All Hooks](Hooks)
