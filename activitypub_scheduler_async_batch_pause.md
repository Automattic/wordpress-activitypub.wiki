
Filters the pause between async batches (in seconds).

## Auto-generated Example

```php
/**
 * Filters the pause between async batches (in seconds).
 *
 * @param int          $async_batch_pause 
 * @param string|false $hook 
 * @return int The filtered value.
 */
function my_activitypub_scheduler_async_batch_pause_callback( int $async_batch_pause, string|false $hook = null ) {
    // Your code here.
    return $async_batch_pause;
}
add_filter( 'activitypub_scheduler_async_batch_pause', 'my_activitypub_scheduler_async_batch_pause_callback', 10, 2 );
```

## Parameters

- *`int`* `$async_batch_pause` The pause in seconds. Default 30.
- *`string|false|null`* `$hook` The async batch hook being scheduled.

## Files

- [includes/class-scheduler.php:71](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L71)
```php
\apply_filters( 'activitypub_scheduler_async_batch_pause', 30, $hook )
```



[← All Hooks](Hooks)
