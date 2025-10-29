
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
 * @return array The filtered value.
 */
function my_activitypub_inbox__callback( array $data, int $user_id, Activitypub\Activity|\WP_Error $activity, string $context ) {
    // Your code here.
    return $data;
}
add_filter( 'activitypub_inbox_', 'my_activitypub_inbox__callback', 10, 4 );
```

## Parameters

- *`array`* `$data` The data array.
- *`int`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.
- *`string`* `$context` The context of the request (shared_inbox when called from shared inbox endpoint).

## Files

- [includes/rest/class-actors-inbox-controller.php:200](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L200)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_INBOX )
```

- [includes/rest/class-inbox-controller.php:199](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L199)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity, Inbox::CONTEXT_SHARED_INBOX )
```



[← All Hooks](Hooks)
