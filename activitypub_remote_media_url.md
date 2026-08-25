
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

- [includes/class-blocks.php:533](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L533)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:576](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L576)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'media', $entity_id, array() )
```

- [includes/class-blocks.php:617](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L617)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:658](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L658)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
```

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

- [includes/collection/class-remote-actors.php:917](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L917)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', $id, array() )
```



[← All Hooks](Hooks)
