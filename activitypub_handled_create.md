# activitypub_handled_create


Fires after a Create activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after a Create activity has been handled.
 *
 * @param array                $activity 
 * @param int                  $user_id 
 * @param WP_Comment|\WP_Error $state 
 * @param WP_Comment|\WP_Error $reaction 
 * @return array The filtered value.
 */
function my_activitypub_handled_create_callback( array $activity, int $user_id, WP_Comment|\WP_Error $state, WP_Comment|\WP_Error $reaction = null ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_create', 'my_activitypub_handled_create_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The activity-object.
- *`int`* `$user_id` The id of the local blog-user.
- *`WP_Comment|\WP_Error`* `$state` The comment object or WP_Error.
- *`WP_Comment|\WP_Error|null`* `$reaction` The reaction object or WP_Error.

## Files

- [includes/handler/class-create.php:90](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-create.php#L90)
```php
\do_action( 'activitypub_handled_create', $activity, $user_id, $state, $reaction )
```



[← All Hooks](Hooks)
