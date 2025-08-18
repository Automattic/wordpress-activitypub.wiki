# activitypub_attachment_ids


Filter the attachment IDs for a post.

## Auto-generated Example

```php
/**
 * Filter the attachment IDs for a post.
 *
 * @param array   $media 
 * @param WP_Post $item 
 * @return array The filtered attachment IDs.
 */
function my_activitypub_attachment_ids_callback( array $media, WP_Post $item ) {
    // Your code here.
    return $media;
}
add_filter( 'activitypub_attachment_ids', 'my_activitypub_attachment_ids_callback', 10, 2 );
```

## Parameters

- *`array`* `$media` The media array grouped by type.
- *`WP_Post`* `$item` The post object.

## Returns

`array` The filtered attachment IDs.

## Files

- [includes/transformer/class-post.php:338](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L338)
```php
\apply_filters( 'activitypub_attachment_ids', $media, $this->item )
```



[← All Hooks](Hooks)
