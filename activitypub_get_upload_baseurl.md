
Filters the upload base URL.

## Auto-generated Example

```php
add_filter(
    'activitypub_get_upload_baseurl',
    function ( $string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl ) {
        // Your code here
        return $string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl;
    }
);
```

## Parameters

- `$string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl` Other variable names: `$baseurl`

## Files

- [includes/functions.php:1407](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1407)
```php
apply_filters( 'activitypub_get_upload_baseurl', $upload_dir['baseurl'] )
```



[Hooks](Hooks)
