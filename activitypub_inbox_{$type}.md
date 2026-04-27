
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
- *`int|null`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`string`* `$context` The context of the request.

## Files

- [local/class-cli.php:238](https://github.com/Automattic/wordpress-activitypub/blob/trunk/local/class-cli.php#L238)
```php
\do_action( 'activitypub_inbox_' . $type, $activity_data, $user_ids, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-inbox-controller.php:208](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L208)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_SHARED_INBOX )
```

- [includes/rest/class-actors-inbox-controller.php:306](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L306)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_INBOX )
```



[← All Hooks](Hooks)
