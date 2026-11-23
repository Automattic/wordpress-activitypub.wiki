
Filters how many uses a caller has per window.


minute), `mail` or `comment_mail` (notification mails per recipient
and hour).

## Auto-generated Example

```php
/**
 * Filters how many uses a caller has per window.
 * 
 * 
 * minute), `mail` or `comment_mail` (notification mails per recipient
 * and hour).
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

- [includes/class-throttle.php:46](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-throttle.php#L46)
```php
\apply_filters( 'activitypub_rate_limit', $limit, $bucket )
```



[← All Hooks](Hooks)
