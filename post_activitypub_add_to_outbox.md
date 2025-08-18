# post_activitypub_add_to_outbox


Action triggered after an object has been added to the outbox.

## Auto-generated Example

```php
/**
 * Action triggered after an object has been added to the outbox.
 *
 * @param int                  $outbox_activity_id 
 * @param Activitypub\Activity $activity 
 * @param int                  $user_id 
 * @param string               $content_visibility 
 * @return int The filtered value.
 */
function my_post_activitypub_add_to_outbox_callback( int $outbox_activity_id, Activitypub\Activity $activity, int $user_id, string $content_visibility ) {
    // Your code here.
    return $outbox_activity_id;
}
add_filter( 'post_activitypub_add_to_outbox', 'my_post_activitypub_add_to_outbox_callback', 10, 4 );
```

## Parameters

- *`int`* `$outbox_activity_id` The ID of the outbox item.
- *`Activitypub\Activity`* `$activity` The activity object.
- *`int`* `$user_id` The User-ID.
- *`string`* `$content_visibility` The visibility of the content. See `constants.php` for possible values: `ACTIVITYPUB_CONTENT_VISIBILITY_*`.

## Files

- [includes/functions.php:1540](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1540)
```php
\do_action( 'post_activitypub_add_to_outbox', $outbox_activity_id, $activity, $user_id, $content_visibility )
```



[← All Hooks](Hooks)
