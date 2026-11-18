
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
- *`string`* `$string_context_the_context` Other variable names: `$emoji`, `$cache_context`, `$audio`, `$video`, `$avatar`
- *`string|null`* `$entity_id` The entity ID.
- *`array`* `$options` Additional options.

## Files

- [includes/class-blocks.php:648](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L648)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:701](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L701)
```php
\apply_filters( 'activitypub_remote_media_url', $url, $cache_context, $entity_id, array() )
```

- [includes/class-blocks.php:784](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L784)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:825](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L825)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
```

- [includes/collection/class-remote-actors.php:1072](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L1072)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', $id, array() )
```

- [includes/class-emoji.php:262](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-emoji.php#L262)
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
