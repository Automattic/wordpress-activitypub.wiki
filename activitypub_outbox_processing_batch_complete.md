
Fires when the batch of followers is complete.

## Auto-generated Example

```php
add_filter(
   'activitypub_outbox_processing_batch_complete',
    function(
        array $inboxes,
        string $json,
        int $actor_id,
        int $outbox_item_id,
        int $batch_size,
        int $offset
    ) {
        // Your code here.
        return $inboxes;
    },
    10,
    6
);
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
