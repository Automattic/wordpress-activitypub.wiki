
Fires after an Announce has been received.

## Auto-generated Example

```php
/**
 * Fires after an Announce has been received.
 *
 * @param array                         $object 
 * @param int                           $user_id 
 * @param string                        $type 
 * @param Activitypub\Activity\Activity $activity 
 * @param string                        $context 
 * @return array The filtered value.
 */
function my_activitypub_inbox_callback( array $object, int $user_id, string $type, Activitypub\Activity\Activity $activity = null, string $context = null ) {
    // Your code here.
    return $object;
}
add_filter( 'activitypub_inbox', 'my_activitypub_inbox_callback', 10, 4 );
```

## Parameters

- *`array`* `$object` The object.
- *`int`* `$user_id` The id of the local blog-user.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity\Activity|null`* `$activity` The activity object.
- *`string`* `$context` The context of the request (shared_inbox when called from shared inbox endpoint).

## Files

- [includes/rest/class-actors-inbox-controller.php:189](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L189)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-inbox-controller.php:187](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L187)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_SHARED_INBOX )
```

- [includes/handler/class-announce.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L74)
```php
\do_action( 'activitypub_inbox', $object, $user_id, $type, $activity )
```



[← All Hooks](Hooks)
