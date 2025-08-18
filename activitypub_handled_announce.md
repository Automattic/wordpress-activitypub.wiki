# activitypub_handled_announce


Fires after an Announce has been saved.

## Auto-generated Example

```php
/**
 * Fires after an Announce has been saved.
 *
 * @param array             $activity 
 * @param int               $user_id 
 * @param Activitypub\mixed $state 
 * @param Activitypub\mixed $reaction 
 */
function my_activitypub_handled_announce_callback( array $activity, int $user_id, Activitypub\mixed $state, Activitypub\mixed $reaction ) {
    // Your code here.
}
add_action( 'activitypub_handled_announce', 'my_activitypub_handled_announce_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The activity-object.
- *`int`* `$user_id` The id of the local blog-user.
- *`Activitypub\mixed`* `$state` The state of the reaction.
- *`Activitypub\mixed`* `$reaction` The reaction.

## Files

- [includes/handler/class-announce.php:124](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L124)
```php
do_action( 'activitypub_handled_announce', $activity, $user_id, $state, $reaction )
```



[← All Hooks](Hooks)
