
Filters a remote media URL before use.

Cache handlers hook into this filter to provide lazy caching.
Returns cached local URL if available, otherwise original URL.

## Auto-generated Example

```php
/**
 * Filters a remote media URL before use.
 * 
 * Cache handlers hook into this filter to provide lazy caching.
 * Returns cached local URL if available, otherwise original URL.
 *
 * @param string $url 
 * @param string $string_context_the_context 
 * @param int    $entity_id 
 * @param array  $options 
 * @return string The filtered value.
 */
function my_activitypub_remote_media_url_callback( string $url, string $string_context_the_context, int $entity_id = null, array $options ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_remote_media_url', 'my_activitypub_remote_media_url_callback', 10, 4 );
```

## Parameters

- *`string`* `$url` The remote avatar URL.
- *`string`* `$string_context_the_context` Other variable names: `$emoji`, `$media`, `$audio`, `$video`, `$avatar`
- *`int|null`* `$entity_id` The entity ID (actor post ID, post ID, or null for emoji).
- *`array`* `$options` Additional options.

## Files

- [includes/class-emoji.php:237](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-emoji.php#L237)
```php
\apply_filters(
				'activitypub_remote_media_url',
				$url,
				'emoji',
				null,
				array( 'updated' => $tag['updated'] ?? null )
			)
```

- [includes/class-blocks.php:631](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L631)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:674](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L674)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'media', $entity_id, array() )
```

- [includes/class-blocks.php:715](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L715)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:756](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L756)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
```

- [includes/collection/class-remote-actors.php:1001](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L1001)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', $id, array() )
```



[← All Hooks](Hooks)
