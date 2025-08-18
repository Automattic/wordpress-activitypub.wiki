# activitypub_get_outbox_activity


Filters the Activity object before it is returned.

## Auto-generated Example

```php
/**
 * Filters the Activity object before it is returned.
 *
 * @param Activitypub\Activity $activity 
 * @param WP_Post              $outbox_item 
 * @return Activitypub\Activity The filtered value.
 */
function my_activitypub_get_outbox_activity_callback( Activitypub\Activity $activity, WP_Post $outbox_item ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_get_outbox_activity', 'my_activitypub_get_outbox_activity_callback', 10, 2 );
```

## Parameters

- *`Activitypub\Activity`* `$activity` The Activity object.
- *`WP_Post`* `$outbox_item` The outbox item post object.

## Files

- [includes/collection/class-outbox.php:277](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-outbox.php#L277)
```php
apply_filters( 'activitypub_get_outbox_activity', $activity, $outbox_item )
```



[← All Hooks](Hooks)
