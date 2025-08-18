# activitypub_outbox_processing_batch_complete


Fires when the batch of followers is complete.

## Auto-generated Example

```php
/**
 * Fires when the batch of followers is complete.
 *
 * @param array  $inboxes 
 * @param string $json 
 * @param int    $actor_id 
 * @param int    $outbox_item_id 
 * @param int    $batch_size 
 * @param int    $offset 
 * @return array The filtered value.
 */
function my_activitypub_outbox_processing_batch_complete_callback( array $inboxes, string $json, int $actor_id, int $outbox_item_id, int $batch_size, int $offset ) {
    // Your code here.
    return $inboxes;
}
add_filter( 'activitypub_outbox_processing_batch_complete', 'my_activitypub_outbox_processing_batch_complete_callback', 10, 6 );
```

## Parameters

- *`array`* `$inboxes` The inboxes.
- *`string`* `$json` The ActivityPub Activity JSON
- *`int`* `$actor_id` The actor ID.
- *`int`* `$outbox_item_id` The Outbox item ID.
- *`int`* `$batch_size` The batch size.
- *`int`* `$offset` The offset.

## Files

- [includes/class-dispatcher.php:140](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L140)
```php
\do_action( 'activitypub_outbox_processing_batch_complete', $inboxes, $json, $outbox_item->post_author, $outbox_item_id, $batch_size, $offset )
```



[← All Hooks](Hooks)
