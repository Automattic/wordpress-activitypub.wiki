
Fires before an HTTP GET request is made.

## Auto-generated Example

```php
/**
 * Fires before an HTTP GET request is made.
 *
 * @param string $url 
 */
function my_activitypub_pre_http_get_callback( string $url ) {
    // Your code here.
}
add_action( 'activitypub_pre_http_get', 'my_activitypub_pre_http_get_callback' );
```

## Parameters

- *`string`* `$url` The URL endpoint.

## Files

- [includes/class-http.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L128)
```php
\do_action( 'activitypub_pre_http_get', $url )
```



[← All Hooks](Hooks)
