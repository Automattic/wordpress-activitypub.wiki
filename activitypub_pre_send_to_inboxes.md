
Fires before sending an Activity to inboxes.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_send_to_inboxes',
    function(
        string $json,
        array $inboxes,
        int $outbox_item_id
    ) {
        // Your code here.
        return $json;
    },
    10,
    3
);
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
