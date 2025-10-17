
Fires when a Create activity is received for an existing object.

## Auto-generated Example

```php
/**
 * Fires when a Create activity is received for an existing object.
 *
 * @param array                         $activity 
 * @param int                           $user_id 
 * @param Activitypub\Activity\Activity $activity_object 
 * @return array The filtered value.
 */
function my_activitypub_inbox_create_callback( array $activity, int $user_id, Activitypub\Activity\Activity $activity_object ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_inbox_create', 'my_activitypub_inbox_create_callback', 10, 3 );
```

## Parameters

- *`array`* `$activity` The activity-object.
- *`int`* `$user_id` The id of the local blog-user.
- *`Activitypub\Activity\Activity`* `$activity_object` The activity object.

## Files

- [includes/handler/class-update.php:114](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-update.php#L114)
```php
\do_action( 'activitypub_inbox_create', $activity, $user_id, $activity_object )
```



[← All Hooks](Hooks)
