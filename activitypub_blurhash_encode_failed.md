
Fires when the cron-deferred encoder fails to produce a
hash for an attachment. Monitoring integrations can hook
this to count blurhash-encode failures over time.

## Auto-generated Example

```php
/**
 * Fires when the cron-deferred encoder fails to produce a
 * hash for an attachment. Monitoring integrations can hook
 * this to count blurhash-encode failures over time.
 *
 * @param int $attachment_id 
 */
function my_activitypub_blurhash_encode_failed_callback( int $attachment_id ) {
    // Your code here.
}
add_action( 'activitypub_blurhash_encode_failed', 'my_activitypub_blurhash_encode_failed_callback' );
```

## Parameters

- *`int`* `$attachment_id` The attachment ID that failed to encode.

## Files

- [includes/class-blurhash.php:691](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blurhash.php#L691)
```php
\do_action( 'activitypub_blurhash_encode_failed', $attachment_id )
```



[← All Hooks](Hooks)
