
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

- [includes/rest/class-inbox-controller.php:167](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L167)
```php
\do_action( 'activitypub_rest_inbox_disallowed', $data, null, $type, $activity )
```

- [includes/rest/class-inbox-controller.php:183](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L183)
```php
\do_action( 'activitypub_rest_inbox_disallowed', $data, $user_id, $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:427](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L427)
```php
\do_action( 'activitypub_rest_inbox_disallowed', $data, $user_id, $type, $activity )
```



[← All Hooks](Hooks)
