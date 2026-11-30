
Filters the media of a block, so that a plugin can add the media of its own blocks.

The filter runs for the saved blocks and for the blocks a logged-out visitor sees,
and media is attached when both runs return it. A block whose markup does not have
the class WordPress generates for it has to name its class with the
`activitypub_block_class` filter, or it never counts as visible.

## Auto-generated Example

```php
/**
 * Filters the media of a block, so that a plugin can add the media of its own blocks.
 * 
 * The filter runs for the saved blocks and for the blocks a logged-out visitor sees,
 * and media is attached when both runs return it. A block whose markup does not have
 * the class WordPress generates for it has to name its class with the
 * `activitypub_block_class` filter, or it never counts as visible.
 *
 * @param array $media 
 * @param array $block 
 * @return array The filtered value.
 */
function my_activitypub_block_media_callback( array $media, array $block ) {
    // Your code here.
    return $media;
}
add_filter( 'activitypub_block_media', 'my_activitypub_block_media_callback', 10, 2 );
```

## Parameters

- *`array`* `$media` The media array grouped by type (`image`, `audio`, `video`), each item with an `id`.
- *`array`* `$block` The parsed block. It always has a name.

## Files

- [includes/transformer/class-post.php:1111](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L1111)
```php
\apply_filters( 'activitypub_block_media', $media, $block )
```



[← All Hooks](Hooks)
