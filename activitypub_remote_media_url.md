
Filters a remote video URL for caching.

## Auto-generated Example

```php
/**
 * Filters a remote video URL for caching.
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

- *`string`* `$url` The remote image URL.
- *`string`* `$string_context_the_context` Other variable names: `$avatar`, `$emoji`, `$media`, `$audio`, `$video`
- *`int|null`* `$entity_id` The entity ID.
- *`array`* `$options` Additional options.

## Files

- [includes/collection/class-remote-actors.php:816](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L816)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', $id, array() )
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



[← All Hooks](Hooks)
