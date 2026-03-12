
Filters a remote media URL for caching.

## Auto-generated Example

```php
/**
 * Filters a remote media URL for caching.
 *
 * @param string $url 
 * @param string $string_context_the_context 
 * @param string $entity_id 
 * @param array  $options 
 * @return string The filtered value.
 */
function my_activitypub_remote_media_url_callback( string $url, string $string_context_the_context, string $entity_id = null, array $options ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_remote_media_url', 'my_activitypub_remote_media_url_callback', 10, 4 );
```

## Parameters

- *`string`* `$url` The remote avatar URL.
- *`string`* `$string_context_the_context` Other variable names: `$emoji`, `$media`, `$audio`, `$video`, `$avatar`
- *`string|null`* `$entity_id` The entity ID.
- *`array`* `$options` Additional options.

## Files

- [includes/class-blocks.php:512](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L512)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:555](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L555)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'media', $entity_id, array() )
```

- [includes/class-blocks.php:596](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L596)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:637](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L637)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
```

- [includes/collection/class-remote-actors.php:816](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L816)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', $id, array() )
```

- [includes/class-emoji.php:231](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-emoji.php#L231)
```php
\apply_filters(
				'activitypub_remote_media_url',
				$url,
				'emoji',
				null,
				array( 'updated' => $tag['updated'] ?? null )
			)
```



[← All Hooks](Hooks)
