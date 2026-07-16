
Fires after an Announce has been received.

## Auto-generated Example

```php
/**
 * Fires after an Announce has been received.
 *
 * @param array                         $object 
 * @param Activitypub\int[]             $user_ids 
 * @param string                        $type 
 * @param Activitypub\Activity\Activity $activity 
 * @param string                        $context 
 */
function my_activitypub_inbox_callback( array $object, Activitypub\int[] $user_ids, string $type, Activitypub\Activity\Activity $activity = null, string $context = null ) {
    // Your code here.
}
add_action( 'activitypub_inbox', 'my_activitypub_inbox_callback', 10, 4 );
```

## Parameters

- *`array`* `$object` The object.
- *`Activitypub\int[]`* `$user_ids` The ids of the local blog-users.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity\Activity|null`* `$activity` The activity object.
- *`string`* `$context` The context of the request.

## Files

- [includes/rest/class-inbox-controller.php:198](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L198)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_SHARED_INBOX )
```

- [includes/rest/class-actors-inbox-controller.php:337](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L337)
```php
\do_action( 'activitypub_inbox', $data, $user_id, $type, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/handler/class-announce.php:109](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-announce.php#L109)
```php
\do_action( 'activitypub_inbox', $object, (array) $user_ids, $type, $activity )
```

- [local/class-cli.php:237](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L237)
```php
\do_action( 'activitypub_inbox', $activity_data, $user_ids, $type, $activity, Inbox::CONTEXT_INBOX )
```



[← All Hooks](Hooks)
