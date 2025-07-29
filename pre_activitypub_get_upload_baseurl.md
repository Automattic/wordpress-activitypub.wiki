
Early filter to allow plugins to set the upload base URL.

## Auto-generated Example

```php
add_filter(
   'pre_activitypub_get_upload_baseurl',
    'my_pre_activitypub_get_upload_baseurl_callback'
);

function my_pre_activitypub_get_upload_baseurl_callback( string|false $maybe_upload_dir ) {
    // Your code here.
    return $maybe_upload_dir;
}
```

## Parameters

- *`string|false`* `$maybe_upload_dir` The upload base URL or false if not set.

## Files

- [includes/functions.php:1393](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1393)
```php
apply_filters( 'pre_activitypub_get_upload_baseurl', false )
```



[← All Hooks](Hooks)
