
ActivityPub inbox disallowed activity.

## Auto-generated Example

```php
/**
 * ActivityPub inbox disallowed activity.
 *
 * @param array                          $data 
 * @param int                            $user_id 
 * @param string                         $type 
 * @param Activitypub\Activity|\WP_Error $activity 
 */
function my_activitypub_rest_inbox_disallowed_callback( array $data, int $user_id = null, string $type, Activitypub\Activity|\WP_Error $activity ) {
    // Your code here.
}
add_action( 'activitypub_rest_inbox_disallowed', 'my_activitypub_rest_inbox_disallowed_callback', 10, 4 );
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-inbox-controller.php:150](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L150)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, null, $type, $activity )
```

- [includes/rest/class-inbox-controller.php:175](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L175)
```php
\do_action( 'activitypub_rest_inbox_disallowed', $data, $actor->get__id(), $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:191](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L191)
```php
do_action( 'activitypub_rest_inbox_disallowed', $data, $user->get__id(), $type, $activity )
```



[← All Hooks](Hooks)
