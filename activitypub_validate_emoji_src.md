
Filters whether a remote emoji URL is valid.

Use this filter to explicitly allow remote emoji URLs when needed
(e.g., for CDN proxying).

## Auto-generated Example

```php
/**
 * Filters whether a remote emoji URL is valid.
 * 
 * Use this filter to explicitly allow remote emoji URLs when needed
 * (e.g., for CDN proxying).
 *
 * @param bool   $valid 
 * @param string $value 
 * @return bool The filtered value.
 */
function my_activitypub_validate_emoji_src_callback( bool $valid, string $value ) {
    // Your code here.
    return $valid;
}
add_filter( 'activitypub_validate_emoji_src', 'my_activitypub_validate_emoji_src_callback', 10, 2 );
```

## Parameters

- *`bool`* `$valid` Whether the URL is valid.
- *`string`* `$value` The emoji src URL.

## Files

- [includes/class-emoji.php:167](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-emoji.php#L167)
```php
\apply_filters( 'activitypub_validate_emoji_src', $allow_remote, $value )
```



[← All Hooks](Hooks)
