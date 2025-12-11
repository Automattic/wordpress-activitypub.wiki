
Fires after an ActivityPub Inbox activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Inbox activity has been handled.
 *
 * @param array                          $data 
 * @param array                          $user_ids 
 * @param string                         $type 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @param WP_Error|int                   $result 
 * @param mixed $Inbox::CONTEXT_INBOX 
 */
function my_activitypub_handled_inbox_callback( array $data, array $user_ids, string $type, Activitypub\Activity|\WP_Error $activity, WP_Error|int $result, Inbox::CONTEXT_INBOX ) {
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
- `Inbox::CONTEXT_INBOX` Other variable names: `$string_context_the_context_of_the_request`, `$context`, `Inbox::CONTEXT_SHARED_INBOX`

## Files

- [local/class-cli.php:237](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L237)
```php
\do_action( 'activitypub_handled_inbox', $activity_data, $user_ids, $type, $activity, $post_id, Inbox::CONTEXT_INBOX )
```

- [includes/class-scheduler.php:379](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L379)
```php
\do_action( 'activitypub_handled_inbox', $data, $user_ids, $type, $activity, $inbox_item->ID, $context )
```

- [includes/rest/class-actors-inbox-controller.php:303](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L303)
```php
\do_action( 'activitypub_handled_inbox', $data, $user_ids, $type, $activity, $inbox_item->ID, $context )
```

- [includes/rest/class-inbox-controller.php:260](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L260)
```php
\do_action( 'activitypub_handled_inbox', $data, $allowed_recipients, $type, $activity, $result, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
