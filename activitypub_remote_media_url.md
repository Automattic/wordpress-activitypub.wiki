
Filters remote avatar URLs when local caching is skipped.

Allows modifying remote URLs to use a CDN or image proxy service.

## Auto-generated Example

```php
/**
 * Filters remote avatar URLs when local caching is skipped.
 * 
 * Allows modifying remote URLs to use a CDN or image proxy service.
 *
 * @param string $url 
 * @param string $string_main_type_the_media_main_type 
 * @param string $string 
 * @return string The filtered value.
 */
function my_activitypub_remote_media_url_callback( string $url, string $string_main_type_the_media_main_type, string string ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_remote_media_url', 'my_activitypub_remote_media_url_callback', 10, 3 );
```

## Parameters

- *`string`* `$url` The remote avatar URL.
- *`string`* `$string_main_type_the_media_main_type` Other variable names: `$image`, `$main_type`, `string $context The context: 'avatar'.`
- *`string`* `string` $context   The context: 'attachment'. Other variable names: `$emoji`, `$attachment`, `$avatar`

## Files

- [includes/class-attachments.php:224](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-attachments.php#L224)
```php
\apply_filters( 'activitypub_remote_media_url', $emoji_url, 'image', 'emoji' )
```

- [includes/class-attachments.php:786](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-attachments.php#L786)
```php
\apply_filters( 'activitypub_remote_media_url', $attachment_data['url'], $main_type, 'attachment' )
```

- [includes/collection/class-remote-actors.php:780](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L780)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'image', 'avatar' )
```



[← All Hooks](Hooks)
