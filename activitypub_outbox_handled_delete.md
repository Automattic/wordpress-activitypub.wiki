
Fires after content has been deleted via an outgoing Delete activity.

## Auto-generated Example

```php
/**
 * Fires after content has been deleted via an outgoing Delete activity.
 *
 * @param WP_Post|\WP_Comment $result 
 * @param array               $data 
 * @param int                 $user_id 
 */
function my_activitypub_outbox_handled_delete_callback( WP_Post|\WP_Comment $result, array $data, int $user_id ) {
    // Your code here.
}
add_action( 'activitypub_outbox_handled_delete', 'my_activitypub_outbox_handled_delete_callback', 10, 3 );
```

## Parameters

- *`WP_Post|\WP_Comment`* `$result` The deleted object.
- *`array`* `$data` The activity data.
- *`int`* `$user_id` The user ID.

## Files

- [includes/handler/outbox/class-delete.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/outbox/class-delete.php#L60)
```php
\do_action( 'activitypub_outbox_handled_delete', $result, $data, $user_id )
```



[← All Hooks](Hooks)
