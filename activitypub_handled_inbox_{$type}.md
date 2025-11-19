
Fires after an ActivityPub Inbox activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Inbox activity has been handled.
 *
 * @param array                          $data 
 * @param array                          $user_ids 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @param WP_Error|int                   $result 
 * @param Inbox::CONTEXT_INBOX           $ 
 */
function my_activitypub_handled_inbox_{$type}_callback( array $data = null, array $user_ids = null, Activitypub\Activity|\WP_Error $activity = null, WP_Error|int $result = null, Inbox::CONTEXT_INBOX = null ) {
    // Your code here.
}
add_action( 'activitypub_handled_inbox_*', 'my_activitypub_handled_inbox_{$type}_callback' );
```

## Parameters

- *`array`* `$data` The data array.
- *`array`* `$user_ids` The user IDs.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`WP_Error|int`* `$result` The ID of the inbox item that was created, or WP_Error if failed.
- `Inbox::CONTEXT_INBOX` Other variable names: `$string_context_the_context_of_the_request`, `$context`, `Inbox::CONTEXT_SHARED_INBOX`

## Files

- [local/class-cli.php:238](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L238)
```php
\do_action( 'activitypub_handled_inbox_' . $type, $activity_data, $user_ids, $activity, $post_id, Inbox::CONTEXT_INBOX )
```

- [includes/class-scheduler.php:418](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L418)
```php
\do_action( 'activitypub_handled_inbox_' . $type, $data, $user_ids, $activity, $inbox_item->ID, $context )
```

- [includes/rest/class-actors-inbox-controller.php:314](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L314)
```php
\do_action( 'activitypub_handled_inbox_' . $type, $data, $user_ids, $activity, $inbox_item->ID, $context )
```

- [includes/rest/class-inbox-controller.php:271](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L271)
```php
\do_action( 'activitypub_handled_inbox_' . $type, $data, $allowed_recipients, $activity, $result, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
