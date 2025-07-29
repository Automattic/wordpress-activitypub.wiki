## Auto-generated Example

```php
add_filter(
   'activitypub_send_activity',
    'my_activitypub_send_activity_callback',
    10,
    3
);

function my_activitypub_send_activity_callback(
    $ID,
    self::$batch_size,
    $get_post_meta_phpcs_ignore
) {
    // Your code here.
    return $ID;
}
```

## Parameters

- `$ID`
- `self::$batch_size`
- `$get_post_meta_phpcs_ignore`

## Files

- [includes/class-dispatcher.php:76](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L76)
```php
\do_action(
				'activitypub_send_activity',
				$outbox_item->ID,
				self::$batch_size,
				\get_post_meta( $outbox_item->ID, '_activitypub_outbox_offset', true ) ?: 0 // phpcs:ignore
			)
```



[← All Hooks](Hooks)
