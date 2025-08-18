# activitypub_pre_send_to_inboxes


Fires before sending an Activity to inboxes.

## Auto-generated Example

```php
/**
 * Fires before sending an Activity to inboxes.
 *
 * @param string $json 
 * @param array  $inboxes 
 * @param int    $outbox_item_id 
 * @return string The filtered value.
 */
function my_activitypub_pre_send_to_inboxes_callback( string $json, array $inboxes, int $outbox_item_id ) {
    // Your code here.
    return $json;
}
add_filter( 'activitypub_pre_send_to_inboxes', 'my_activitypub_pre_send_to_inboxes_callback', 10, 3 );
```

## Parameters

- *`string`* `$json` The ActivityPub Activity JSON.
- *`array`* `$inboxes` The inboxes to send to.
- *`int`* `$outbox_item_id` The Outbox item ID.

## Files

- [includes/class-dispatcher.php:189](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L189)
```php
\do_action( 'activitypub_pre_send_to_inboxes', $json, $inboxes, $outbox_item_id )
```



[← All Hooks](Hooks)
