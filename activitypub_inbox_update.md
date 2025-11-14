
Fires when a Create activity is received for an existing object.

## Auto-generated Example

```php
/**
 * Fires when a Create activity is received for an existing object.
 *
 * @param array                         $activity 
 * @param Activitypub\int[]             $user_ids 
 * @param Activitypub\Activity\Activity $activity_object 
 */
function my_activitypub_inbox_update_callback( array $activity, Activitypub\int[] $user_ids, Activitypub\Activity\Activity $activity_object ) {
    // Your code here.
}
add_action( 'activitypub_inbox_update', 'my_activitypub_inbox_update_callback', 10, 3 );
```

## Parameters

- *`array`* `$activity` The activity-object.
- *`Activitypub\int[]`* `$user_ids` The ids of the local blog-users.
- *`Activitypub\Activity\Activity`* `$activity_object` The activity object.

## Files

- [includes/handler/class-create.php:88](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L88)
```php
\do_action( 'activitypub_inbox_update', $activity, (array) $user_ids, $activity_object )
```

- [includes/handler/class-create.php:126](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L126)
```php
\do_action( 'activitypub_inbox_update', $activity, (array) $user_ids, $activity_object )
```



[← All Hooks](Hooks)
