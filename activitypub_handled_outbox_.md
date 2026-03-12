
Fires when an activity has been added to the outbox.

Handlers can implement side effects like creating WordPress posts.

## Auto-generated Example

```php
/**
 * Fires when an activity has been added to the outbox.
 * 
 * Handlers can implement side effects like creating WordPress posts.
 *
 * @param array                $data 
 * @param int                  $user_id 
 * @param Activitypub\Activity $activity 
 * @param int                  $outbox_id 
 */
function my_activitypub_handled_outbox__callback( array $data, int $user_id, Activitypub\Activity $activity, int $outbox_id ) {
    // Your code here.
}
add_action( 'activitypub_handled_outbox_', 'my_activitypub_handled_outbox__callback', 10, 4 );
```

## Parameters

- *`array`* `$data` The activity data array.
- *`int`* `$user_id` The user ID.
- *`Activitypub\Activity`* `$activity` The Activity object.
- *`int`* `$outbox_id` The outbox post ID.

## Files

- [includes/class-dispatcher.php:571](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L571)
```php
\do_action( 'activitypub_handled_outbox_' . \strtolower( $type ), $data, $user_id, $activity, $outbox_id )
```



[← All Hooks](Hooks)
