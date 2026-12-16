
Filters how many uses a caller has per window.

For the `stream` bucket, which `Rest\Event_Stream` asks for, it is how many event streams
an account may have open at once.


minute), `mail` or `comment_mail` (notification mails per recipient
and hour) or `stream` (see above).

## Auto-generated Example

```php
/**
 * Filters how many uses a caller has per window.
 * 
 * For the `stream` bucket, which `Rest\Event_Stream` asks for, it is how many event streams
 * an account may have open at once.
 * 
 * 
 * minute), `mail` or `comment_mail` (notification mails per recipient
 * and hour) or `stream` (see above).
 *
 * @param int    $limit 
 * @param string $bucket 
 * @return int The filtered value.
 */
function my_activitypub_rate_limit_callback( int $limit, string $bucket ) {
    // Your code here.
    return $limit;
}
add_filter( 'activitypub_rate_limit', 'my_activitypub_rate_limit_callback', 10, 2 );
```

## Parameters

- *`int`* `$limit` The allowance the caller asks for.
- *`string`* `$bucket` What is being limited, for example `interactions` (requests per

## Files

- [includes/rest/trait-event-stream.php:104](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/trait-event-stream.php#L104)
```php
\apply_filters( 'activitypub_rate_limit', 10, 'stream' )
```

- [includes/class-throttle.php:49](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-throttle.php#L49)
```php
\apply_filters( 'activitypub_rate_limit', $limit, $bucket )
```



[← All Hooks](Hooks)
