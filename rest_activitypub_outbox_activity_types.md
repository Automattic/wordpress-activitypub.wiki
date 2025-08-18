# rest_activitypub_outbox_activity_types


Filters the list of activity types to include in the outbox.

## Auto-generated Example

```php
/**
 * Filters the list of activity types to include in the outbox.
 *
 * @param Activitypub\string[] $activity_types 
 * @return Activitypub\string[] The filtered value.
 */
function my_rest_activitypub_outbox_activity_types_callback( Activitypub\string[] $activity_types ) {
    // Your code here.
    return $activity_types;
}
add_filter( 'rest_activitypub_outbox_activity_types', 'my_rest_activitypub_outbox_activity_types_callback' );
```

## Parameters

- *`Activitypub\string[]`* `$activity_types` The list of activity types.

## Files

- [includes/collection/class-outbox.php:329](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-outbox.php#L329)
```php
\apply_filters( 'rest_activitypub_outbox_activity_types', array( 'Announce', 'Create', 'Like', 'Update' ) )
```

- [includes/rest/class-outbox-controller.php:118](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L118)
```php
apply_filters( 'rest_activitypub_outbox_activity_types', array( 'Announce', 'Create', 'Like', 'Update' ) )
```



[← All Hooks](Hooks)
