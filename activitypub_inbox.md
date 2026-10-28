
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
 * @param string                         $context 
 */
function my_activitypub_inbox_callback( array $data, int $user_id, string $type, Activitypub\Activity|\WP_Error $activity, string $context = null ) {
    // Your code here.
}
add_action( 'activitypub_inbox', 'my_activitypub_inbox_callback', 10, 4 );
```

## Parameters

- *`array`* `$data` The data array.
- *`int`* `$user_id` The user ID.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`string`* `$context` The context of the request (shared_inbox when called from shared inbox endpoint).

## Files

- [local/class-cli.php:237](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L237)
```php
\do_action( 'activitypub_inbox', $activity_data, $user_ids, $type, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/handler/class-announce.php:135](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L135)
```php
\do_action( 'activitypub_inbox', $object, (array) $user_ids, $type, $activity )
```

- [includes/rest/class-actors-inbox-controller.php:440](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L440)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-inbox-controller.php:200](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L200)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
