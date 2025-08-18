# activitypub_surge_cache_config_file


Filter the config file path.

## Auto-generated Example

```php
/**
 * Filter the config file path.
 *
 * @param string|false $config_file 
 * @return string|false The filtered value.
 */
function my_activitypub_surge_cache_config_file_callback( string|false $config_file ) {
    // Your code here.
    return $config_file;
}
add_filter( 'activitypub_surge_cache_config_file', 'my_activitypub_surge_cache_config_file_callback' );
```

## Parameters

- *`string|false`* `$config_file` The config file path.

## Files

- [integration/class-surge.php:131](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-surge.php#L131)
```php
\apply_filters( 'activitypub_surge_cache_config_file', $config_file )
```



[← All Hooks](Hooks)
