
Fires after an outgoing Announce activity has been processed.

## Auto-generated Example

```php
/**
 * Fires after an outgoing Announce activity has been processed.
 *
 * @param string $object_url 
 * @param array  $data 
 * @param int    $user_id 
 */
function my_activitypub_outbox_announce_sent_callback( string $object_url, array $data, int $user_id ) {
    // Your code here.
}
add_action( 'activitypub_outbox_announce_sent', 'my_activitypub_outbox_announce_sent_callback', 10, 3 );
```

## Parameters

- *`string`* `$object_url` The URL of the announced object.
- *`array`* `$data` The activity data.
- *`int`* `$user_id` The user ID.

## Files

- [includes/handler/outbox/class-announce.php:45](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/outbox/class-announce.php#L45)
```php
\do_action( 'activitypub_outbox_announce_sent', $object_url, $data, $user_id )
```



[← All Hooks](Hooks)
