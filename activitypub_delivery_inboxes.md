
Filters the inboxes an Activity is about to be sent to.

Runs for every delivery: the first one, each batch of followers and each retry. Return an
empty array to stop the Activity, for example when the site is no longer public. The
actions for a finished batch still get the list as it was before this filter.

## Auto-generated Example

```php
/**
 * Filters the inboxes an Activity is about to be sent to.
 * 
 * Runs for every delivery: the first one, each batch of followers and each retry. Return an
 * empty array to stop the Activity, for example when the site is no longer public. The
 * actions for a finished batch still get the list as it was before this filter.
 *
 * @param Activitypub\string[] $inboxes 
 * @param Activitypub\Activity $activity 
 * @param int                  $outbox_item_id 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_delivery_inboxes_callback( Activitypub\string[] $inboxes, Activitypub\Activity $activity, int $outbox_item_id ) {
    // Your code here.
    return $inboxes;
}
add_filter( 'activitypub_delivery_inboxes', 'my_activitypub_delivery_inboxes_callback', 10, 3 );
```

## Parameters

- *`Activitypub\string[]`* `$inboxes` The inboxes to send to.
- *`Activitypub\Activity`* `$activity` The Activity.
- *`int`* `$outbox_item_id` The Outbox item ID.

## Files

- [includes/class-dispatcher.php:296](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L296)
```php
\apply_filters( 'activitypub_delivery_inboxes', $inboxes, $activity, $outbox_item_id )
```



[← All Hooks](Hooks)
