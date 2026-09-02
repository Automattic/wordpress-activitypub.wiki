
Early filter to allow plugins to set the upload base URL.

## Auto-generated Example

```php
/**
 * Early filter to allow plugins to set the upload base URL.
 *
 * @param string|false $maybe_upload_dir 
 * @return string|false The filtered value.
 */
function my_pre_activitypub_get_upload_baseurl_callback( string|false $maybe_upload_dir ) {
    // Your code here.
    return $maybe_upload_dir;
}
add_filter( 'pre_activitypub_get_upload_baseurl', 'my_pre_activitypub_get_upload_baseurl_callback' );
```

## Parameters

- *`string|false`* `$maybe_upload_dir` The upload base URL or false if not set.

## Files

- [includes/functions-url.php:135](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-url.php#L135)
```php
\apply_filters( 'pre_activitypub_get_upload_baseurl', false )
```



[← All Hooks](Hooks)
