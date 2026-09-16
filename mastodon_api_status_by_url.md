## Auto-generated Example

```php
/**
 * Callback function for the 'mastodon_api_status_by_url' filter.
 *
 * @param mixed $ret 
 * @param mixed $get_param 
 * @return mixed The filtered value.
 */
function my_mastodon_api_status_by_url_callback( $ret, $get_param ) {
    // Your code here.
    return $ret;
}
add_filter( 'mastodon_api_status_by_url', 'my_mastodon_api_status_by_url_callback', 10, 2 );
```

## Parameters

- `$ret`
- `$get_param`

## Files

- [integration/class-enable-mastodon-apps.php:553](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-enable-mastodon-apps.php#L553)
```php
\apply_filters( 'mastodon_api_status_by_url', null, $request->get_param( 'q' ) )
```



[← All Hooks](Hooks)
