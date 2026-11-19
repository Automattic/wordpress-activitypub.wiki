
Filters the Activity object before it is returned.

The row deliberately keeps more than it sends, a Delete keeps its Tombstone and a hand-built
Like its object, and this is the last point before any consumer sees it.

## Auto-generated Example

```php
/**
 * Filters the Activity object before it is returned.
 * 
 * The row deliberately keeps more than it sends, a Delete keeps its Tombstone and a hand-built
 * Like its object, and this is the last point before any consumer sees it.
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

- [includes/collection/class-outbox.php:453](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-outbox.php#L453)
```php
\apply_filters( 'activitypub_get_outbox_activity', $activity, $outbox_item )
```



[← All Hooks](Hooks)
