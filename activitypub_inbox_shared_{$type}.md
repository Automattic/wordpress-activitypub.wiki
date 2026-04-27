
ActivityPub shared inbox action for specific activity types.

This hook fires once per activity with all recipients.
Preferred for new implementations to avoid duplication.

## Auto-generated Example

```php
/**
 * ActivityPub shared inbox action for specific activity types.
 * 
 * This hook fires once per activity with all recipients.
 * Preferred for new implementations to avoid duplication.
 *
 * @param array                          $data 
 * @param array                          $recipients 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @param string                         $context 
 */
function my_activitypub_inbox_shared_{$type}_callback( array $data = null, array $recipients = null, Activitypub\Activity|\WP_Error $activity = null, string $context = null ) {
    // Your code here.
}
add_action( 'activitypub_inbox_shared_*', 'my_activitypub_inbox_shared_{$type}_callback' );
```

## Parameters

- *`array`* `$data` The data array.
- *`array`* `$recipients` Array of user IDs.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`string`* `$context` The context of the request.

## Files

- [includes/rest/class-inbox-controller.php:241](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L241)
```php
\do_action( 'activitypub_inbox_shared_' . $type, $data, $allowed_recipients, $activity, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
