# activitypub_get_upload_baseurl


Filters the upload base URL.

## Auto-generated Example

```php
/**
 * Filters the upload base URL.
 *
 * @param mixed $string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl 
 * @return mixed The filtered value.
 */
function my_activitypub_get_upload_baseurl_callback( $string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl ) {
    // Your code here.
    return $string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl;
}
add_filter( 'activitypub_get_upload_baseurl', 'my_activitypub_get_upload_baseurl_callback' );
```

## Parameters

- `$string_upload_dir_the_upload_base_url_default_wp_get_upload_dir_baseurl` Other variable names: `$baseurl`

## Files

- [includes/functions.php:1413](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1413)
```php
apply_filters( 'activitypub_get_upload_baseurl', $upload_dir['baseurl'] )
```



[← All Hooks](Hooks)
