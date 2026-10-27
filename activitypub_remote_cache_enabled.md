
Filters whether remote media caching is enabled.

## Auto-generated Example

```php
/**
 * Filters whether remote media caching is enabled.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_activitypub_remote_cache_enabled_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'activitypub_remote_cache_enabled', 'my_activitypub_remote_cache_enabled_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether caching is enabled. Default true.

## Files

- [includes/class-cache.php:77](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-cache.php#L77)
```php
\apply_filters( 'activitypub_remote_cache_enabled', true )
```



[← All Hooks](Hooks)
