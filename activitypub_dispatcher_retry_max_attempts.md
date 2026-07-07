
Filters the maximum number of retry attempts.

## Auto-generated Example

```php
/**
 * Filters the maximum number of retry attempts.
 *
 * @param int $retry_max_attempts 
 * @return int The filtered value.
 */
function my_activitypub_dispatcher_retry_max_attempts_callback( int $retry_max_attempts ) {
    // Your code here.
    return $retry_max_attempts;
}
add_filter( 'activitypub_dispatcher_retry_max_attempts', 'my_activitypub_dispatcher_retry_max_attempts_callback' );
```

## Parameters

- *`int`* `$retry_max_attempts` The maximum number of retry attempts. Default ACTIVITYPUB_OUTBOX_RETRY_MAX_ATTEMPTS.

## Files

- [includes/class-dispatcher.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L74)
```php
\apply_filters( 'activitypub_dispatcher_retry_max_attempts', 3 )
```



[← All Hooks](Hooks)
