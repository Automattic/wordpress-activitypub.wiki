
Filters the batch size for processing outbox items.

## Auto-generated Example

```php
/**
 * Filters the batch size for processing outbox items.
 *
 * @param int $batch_size 
 * @return int The filtered value.
 */
function my_activitypub_dispatcher_batch_size_callback( int $batch_size ) {
    // Your code here.
    return $batch_size;
}
add_filter( 'activitypub_dispatcher_batch_size', 'my_activitypub_dispatcher_batch_size_callback' );
```

## Parameters

- *`int`* `$batch_size` The batch size. Default ACTIVITYPUB_OUTBOX_PROCESSING_BATCH_SIZE.

## Files

- [includes/class-dispatcher.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L60)
```php
\apply_filters( 'activitypub_dispatcher_batch_size', ACTIVITYPUB_OUTBOX_PROCESSING_BATCH_SIZE )
```



[← All Hooks](Hooks)
