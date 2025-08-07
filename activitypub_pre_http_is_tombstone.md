
Fires before checking if the URL is a tombstone.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_http_is_tombstone',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` The URL to check.

## Files

- [includes/class-http.php:190](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L190)
```php
\do_action( 'activitypub_pre_http_is_tombstone', $url )
```



[← All Hooks](Hooks)
