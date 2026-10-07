
Filters how long a fetched object stays in the cache.

## Auto-generated Example

```php
/**
 * Filters how long a fetched object stays in the cache.
 *
 * @param int    $ttl 
 * @param string $url 
 * @param array  $object 
 * @return int The filtered value.
 */
function my_activitypub_proxy_cache_ttl_callback( int $ttl, string $url, array $object ) {
    // Your code here.
    return $ttl;
}
add_filter( 'activitypub_proxy_cache_ttl', 'my_activitypub_proxy_cache_ttl_callback', 10, 3 );
```

## Parameters

- *`int`* `$ttl` Seconds. Default one hour, or what the caller asked for.
- *`string`* `$url` The URL the object was fetched from.
- *`array`* `$object` The object.

## Files

- [includes/class-proxy.php:159](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-proxy.php#L159)
```php
\apply_filters( 'activitypub_proxy_cache_ttl', (int) $args['ttl'], $url, $object )
```



[← All Hooks](Hooks)
