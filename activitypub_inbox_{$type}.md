
ActivityPub inbox action for specific activity types.

## Auto-generated Example

```php
/**
 * ActivityPub inbox action for specific activity types.
 *
 * @param array                          $data 
 * @param int                            $user_id 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @param string                         $context 
 */
function my_activitypub_inbox_{$type}_callback( array $data = null, int $user_id = null, Activitypub\Activity|\WP_Error $activity = null, string $context = null ) {
    // Your code here.
}
add_action( 'activitypub_inbox_*', 'my_activitypub_inbox_{$type}_callback' );
```

## Parameters

- *`array`* `$data` The data array.
- *`int`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`string`* `$context` The context of the request (shared_inbox when called from shared inbox endpoint).

## Files

- [local/class-cli.php:238](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L238)
```php
\do_action( 'activitypub_inbox_' . $type, $activity_data, $user_ids, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-actors-inbox-controller.php:347](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L347)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-inbox-controller.php:210](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L210)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
