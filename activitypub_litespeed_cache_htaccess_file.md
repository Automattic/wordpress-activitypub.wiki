
Filter the htaccess file path.

## Auto-generated Example

```php
/**
 * Filter the htaccess file path.
 *
 * @param string|false $htaccess_file 
 * @return string|false The filtered value.
 */
function my_activitypub_litespeed_cache_htaccess_file_callback( string|false $htaccess_file ) {
    // Your code here.
    return $htaccess_file;
}
add_filter( 'activitypub_litespeed_cache_htaccess_file', 'my_activitypub_litespeed_cache_htaccess_file_callback' );
```

## Parameters

- *`string|false`* `$htaccess_file` The htaccess file path.

## Files

- [integration/class-litespeed-cache.php:225](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-litespeed-cache.php#L225)
```php
\apply_filters( 'activitypub_litespeed_cache_htaccess_file', $htaccess_file )
```



[← All Hooks](Hooks)
