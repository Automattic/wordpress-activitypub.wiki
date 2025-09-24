
ActivityPub inbox action.

## Auto-generated Example

```php
/**
 * ActivityPub inbox action.
 *
 * @param array                          $data 
 * @param int                            $user_id 
 * @param string                         $type 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @return array The filtered value.
 */
function my_activitypub_inbox_callback( array $data, int $user_id = null, string $type, Activitypub\Activity|\WP_Error $activity ) {
    // Your code here.
    return $data;
}
add_filter( 'activitypub_inbox', 'my_activitypub_inbox_callback', 10, 4 );
```

## Parameters

- *`array`* `$data` The data array.
- *`int|null`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/handler/class-announce.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L74)
```php
\do_action( 'activitypub_inbox', $object, $user_id, $type, $activity )
```

- [includes/rest/class-inbox-controller.php:177](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L177)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:188](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L188)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity )
```



[← All Hooks](Hooks)
