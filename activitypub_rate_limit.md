
Filters how many requests a caller may make per minute.

## Auto-generated Example

```php
/**
 * Filters how many requests a caller may make per minute.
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

- *`int`* `$limit` The allowance the endpoint asks for.
- *`string`* `$bucket` What is being limited, for example `interactions`.

## Files

- [includes/rest/trait-rate-limit.php:93](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/trait-rate-limit.php#L93)
```php
\apply_filters( 'activitypub_rate_limit', $limit, $bucket )
```



[← All Hooks](Hooks)
