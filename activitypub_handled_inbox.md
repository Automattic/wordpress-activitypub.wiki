
Fires after any ActivityPub Inbox activity has been handled, regardless of activity type.

This hook is triggered for all activity types processed by the inbox handler.

## Auto-generated Example

```php
/**
 * Fires after any ActivityPub Inbox activity has been handled, regardless of activity type.
 * 
 * This hook is triggered for all activity types processed by the inbox handler.
 *
 * @param array                          $data 
 * @param array                          $user_ids 
 * @param string                         $type 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @param WP_Error|int                   $result 
 * @param mixed $string_context_the_context_of_the_request 
 */
function my_activitypub_handled_inbox_callback( array $data, array $user_ids, string $type, Activitypub\Activity|\WP_Error $activity, WP_Error|int $result, $string_context_the_context_of_the_request ) {
    // Your code here.
}
add_action( 'activitypub_handled_inbox', 'my_activitypub_handled_inbox_callback', 10, 6 );
```

## Parameters

- *`array`* `$data` The data array.
- *`array`* `$user_ids` The user IDs.
- *`string`* `$type` The type of the activity.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`WP_Error|int`* `$result` The ID of the inbox item that was created, or WP_Error if failed.
- `$string_context_the_context_of_the_request` Other variable names: `$context`, `Inbox::CONTEXT_SHARED_INBOX`, `Inbox::CONTEXT_INBOX`

## Files

- [includes/class-scheduler.php:454](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L454)
```php
\do_action( 'activitypub_handled_inbox', $data, $user_ids, $type, $activity, $inbox_item->ID, $context )
```

- [includes/rest/class-inbox-controller.php:271](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L271)
```php
\do_action( 'activitypub_handled_inbox', $data, $allowed_recipients, $type, $activity, $result, Inbox::CONTEXT_SHARED_INBOX )
```

- [includes/rest/class-actors-inbox-controller.php:408](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L408)
```php
\do_action( 'activitypub_handled_inbox', $data, $user_ids, $type, $activity, $inbox_item->ID, $context )
```

- [local/class-cli.php:239](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L239)
```php
\do_action( 'activitypub_handled_inbox', $activity_data, $user_ids, $type, $activity, $post_id, Inbox::CONTEXT_INBOX )
```



[← All Hooks](Hooks)
