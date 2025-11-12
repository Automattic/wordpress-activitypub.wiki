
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
 * @param mixed $string_context_the_context_of_the_request 
 * @return array The filtered value.
 */
function my_activitypub_handled_inbox__callback( array $data, array $user_ids, Activitypub\Activity|\WP_Error $activity, WP_Error|int $result, $string_context_the_context_of_the_request ) {
    // Your code here.
    return $data;
}
add_filter( 'activitypub_handled_inbox_', 'my_activitypub_handled_inbox__callback', 10, 5 );
```

## Parameters

- *`array`* `$data` The data array.
- *`array`* `$user_ids` The user IDs.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`WP_Error|int`* `$result` The ID of the inbox item that was created, or WP_Error if failed.
- `$string_context_the_context_of_the_request` Other variable names: `$context`, `Inbox::CONTEXT_SHARED_INBOX`

## Files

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
