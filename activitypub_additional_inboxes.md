# activitypub_additional_inboxes


Filters the list of inboxes to send the Activity to.

## Auto-generated Example

```php
/**
 * Filters the list of inboxes to send the Activity to.
 *
 * @param array                $inboxes 
 * @param int                  $actor_id 
 * @param Activitypub\Activity $activity 
 * @return array The filtered value.
 */
function my_activitypub_additional_inboxes_callback( array $inboxes, int $actor_id, Activitypub\Activity $activity ) {
    // Your code here.
    return $inboxes;
}
add_filter( 'activitypub_additional_inboxes', 'my_activitypub_additional_inboxes_callback', 10, 3 );
```

## Parameters

- *`array`* `$inboxes` The list of inboxes to send to.
- *`int`* `$actor_id` The actor ID.
- *`Activitypub\Activity`* `$activity` The ActivityPub Activity.

## Files

- [includes/class-dispatcher.php:248](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L248)
```php
apply_filters( 'activitypub_additional_inboxes', array(), $actor_id, $activity )
```



[← All Hooks](Hooks)
