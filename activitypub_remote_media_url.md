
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
- *`string`* `$string_context_the_context` Other variable names: `$avatar`, `$emoji`, `$cache_context`, `$audio`, `$video`
- *`int|null`* `$entity_id` The entity ID.
- *`array`* `$options` Additional options.

## Files

- [includes/collection/class-remote-actors.php:1157](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-remote-actors.php#L1157)
```php
\apply_filters( 'activitypub_remote_media_url', $remote_avatar_url, 'avatar', unescape_guid( $post->guid ), array() )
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

- [includes/class-blocks.php:675](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L675)
```php
\apply_filters(
			'activitypub_remote_media_url',
			$url,
			'emoji',
			null,
			array( 'updated' => $attrs['updated'] ?? null )
		)
```

- [includes/class-blocks.php:745](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L745)
```php
\apply_filters( 'activitypub_remote_media_url', $url, $cache_context, $entity_id, array() )
```

- [includes/class-blocks.php:829](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L829)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'audio', $entity_id, array() )
```

- [includes/class-blocks.php:871](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-blocks.php#L871)
```php
\apply_filters( 'activitypub_remote_media_url', $url, 'video', $entity_id, array() )
```



[← All Hooks](Hooks)
