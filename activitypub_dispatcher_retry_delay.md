
Filters the retry delay unit (in seconds).

Used to calculate exponential backoff: time() + (attempt * attempt * retry_delay_unit).

## Auto-generated Example

```php
/**
 * Filters the retry delay unit (in seconds).
 * 
 * Used to calculate exponential backoff: time() + (attempt * attempt * retry_delay_unit).
 *
 * @param int $retry_delay_unit 
 * @return int The filtered value.
 */
function my_activitypub_dispatcher_retry_delay_callback( int $retry_delay_unit ) {
    // Your code here.
    return $retry_delay_unit;
}
add_filter( 'activitypub_dispatcher_retry_delay', 'my_activitypub_dispatcher_retry_delay_callback' );
```

## Parameters

- *`int`* `$retry_delay_unit` The retry delay unit in seconds. Default ACTIVITYPUB_OUTBOX_RETRY_DELAY_UNIT.

## Files

- [includes/class-dispatcher.php:92](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L92)
```php
\apply_filters( 'activitypub_dispatcher_retry_delay', HOUR_IN_SECONDS )
```



[← All Hooks](Hooks)
