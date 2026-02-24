> **DEPRECATED**
> This hook was deprecated in version unreleased.
> Use `activitypub_remote_cache_enabled` instead.


Filters whether sideloading is enabled.

This filter was introduced in 7.9.1 and replaced by

## Auto-generated Example

```php
/**
 * Filters whether sideloading is enabled.
 * 
 * This filter was introduced in 7.9.1 and replaced by.
 *
 * @param bool   $enabled 
 * @param string $unreleased 
 * @param string $activitypub_remote_cache_enabled 
 * @return bool The filtered value.
 */
function my_activitypub_sideloading_enabled_callback( bool $enabled, string $unreleased, string $activitypub_remote_cache_enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'activitypub_sideloading_enabled', 'my_activitypub_sideloading_enabled_callback', 10, 3 );
```

## Parameters

- *`bool`* `$enabled` Whether sideloading is enabled. Default true.
- *`string`* `$unreleased`
- *`string`* `$activitypub_remote_cache_enabled`

## Files

- [includes/class-cache.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-cache.php#L60)
```php
\apply_filters_deprecated( 'activitypub_sideloading_enabled', array( true ), 'unreleased', 'activitypub_remote_cache_enabled' )
```



[← All Hooks](Hooks)
