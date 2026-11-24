
Filters the allowed MIME types for a cache type.

Use this filter to add or remove allowed MIME types.

## Auto-generated Example

```php
/**
 * Filters the allowed MIME types for a cache type.
 * 
 * Use this filter to add or remove allowed MIME types.
 *
 * @param array $mime_types 
 * @param mixed $string_type_the_cache_type 
 * @return array The filtered value.
 */
function my_activitypub_cache_allowed_mime_types_callback( array $mime_types, $string_type_the_cache_type ) {
    // Your code here.
    return $mime_types;
}
add_filter( 'activitypub_cache_allowed_mime_types', 'my_activitypub_cache_allowed_mime_types_callback', 10, 2 );
```

## Parameters

- *`array`* `$mime_types` Array of allowed MIME types.
- `$string_type_the_cache_type` Other variable names: `$type`

## Files

- [includes/cache/class-file.php:640](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/cache/class-file.php#L640)
```php
\apply_filters( 'activitypub_cache_allowed_mime_types', static::DEFAULT_ALLOWED_MIME_TYPES, $type )
```



[← All Hooks](Hooks)
