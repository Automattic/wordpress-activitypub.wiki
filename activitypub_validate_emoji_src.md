
Filters whether an emoji src URL is valid.

By default, only URLs from the local emoji directory are allowed.
This filter allows additional URLs (e.g., from a CDN) to be accepted
when sideloading is disabled.

## Auto-generated Example

```php
/**
 * Filters whether an emoji src URL is valid.
 * 
 * By default, only URLs from the local emoji directory are allowed.
 * This filter allows additional URLs (e.g., from a CDN) to be accepted
 * when sideloading is disabled.
 *
 * @param bool   $is_valid 
 * @param string $value 
 * @return bool The filtered value.
 */
function my_activitypub_validate_emoji_src_callback( bool $is_valid, string $value ) {
    // Your code here.
    return $is_valid;
}
add_filter( 'activitypub_validate_emoji_src', 'my_activitypub_validate_emoji_src_callback', 10, 2 );
```

## Parameters

- *`bool`* `$is_valid` Whether the URL is valid.
- *`string`* `$value` The emoji src URL being validated.

## Files

- [includes/class-emoji.php:82](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-emoji.php#L82)
```php
\apply_filters( 'activitypub_validate_emoji_src', $is_valid, $value )
```



[← All Hooks](Hooks)
