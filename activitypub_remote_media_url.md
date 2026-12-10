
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

- *`string`* `$url` The remote media URL.
- *`string`* `$string_context_the_context` Other variable names: `$avatar`, `$emoji`, `$cache_context`, `$audio`, `$video`
- *`string|null`* `$entity_id` The entity ID.
- *`array`* `$options` Additional options.

## Files

- [includes/collection/class-remote-actors.php:1162](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L1162)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', unescape_guid( $post->guid ), array() )
```

- [includes/class-blocks.php:683](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L683)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:753](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L753)
```php
\apply_filters( 'activitypub_remote_media_url', $url, $cache_context, $entity_id, array() )
```

- [includes/class-blocks.php:837](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L837)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:879](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L879)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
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
