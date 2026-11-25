## Auto-generated Example

```php
/**
 * Callback function for the 'activitypub_oauth_allow_http_redirect_uri' filter.
 *
 * @param bool $false 
 * @param mixed $uri 
 * @param mixed $parsed 
 * @return bool The filtered value.
 */
function my_activitypub_oauth_allow_http_redirect_uri_callback( bool $false, $uri, $parsed ) {
    // Your code here.
    return $false;
}
add_filter( 'activitypub_oauth_allow_http_redirect_uri', 'my_activitypub_oauth_allow_http_redirect_uri_callback', 10, 3 );
```

## Parameters

- *`bool`* `$false`
- `$uri`
- `$parsed`

## Files

- [includes/oauth/class-client.php:916](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/oauth/class-client.php#L916)
```php
\apply_filters( 'activitypub_oauth_allow_http_redirect_uri', false, $uri, $parsed )
```



[← All Hooks](Hooks)
