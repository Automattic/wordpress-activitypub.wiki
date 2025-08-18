# activitypub_send_activity

## Auto-generated Example

```php
/**
 * Callback function for the 'activitypub_send_activity' filter.
 *
 * @param mixed $ID 
 * @param mixed $self::$batch_size 
 * @param mixed $get_post_meta_phpcs_ignore 
 * @return mixed The filtered value.
 */
function my_activitypub_send_activity_callback( $ID, self::$batch_size, $get_post_meta_phpcs_ignore ) {
    // Your code here.
    return $ID;
}
add_filter( 'activitypub_send_activity', 'my_activitypub_send_activity_callback', 10, 3 );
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
