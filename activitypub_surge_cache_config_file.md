
Filter the config file path.

## Auto-generated Example

```php
add_filter(
    'activitypub_surge_cache_config_file',
    function ( string|false $config_file ) {
        // Your code here
        return $config_file;
    }
);
```

## Parameters

- *`string|false`* `$config_file` The config file path.

## Files

- [integration/class-surge.php:125](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-surge.php#L125)
```php
\apply_filters( 'activitypub_surge_cache_config_file', $config_file )
```



[Hooks](Hooks)
