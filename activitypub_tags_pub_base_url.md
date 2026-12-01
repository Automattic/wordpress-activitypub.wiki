
Filters the tags.pub base URL for tag timeline lookups.

## Auto-generated Example

```php
/**
 * Filters the tags.pub base URL for tag timeline lookups.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_activitypub_tags_pub_base_url_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'activitypub_tags_pub_base_url', 'my_activitypub_tags_pub_base_url_callback' );
```

## Parameters

- *`string`* `string` $base_url The base URL. Default 'https://tags.pub'. Other variable names: `$https___tags_pub`

## Files

- [integration/class-enable-mastodon-apps.php:958](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-enable-mastodon-apps.php#L958)
```php
\apply_filters( 'activitypub_tags_pub_base_url', 'https://tags.pub' )
```



[← All Hooks](Hooks)
