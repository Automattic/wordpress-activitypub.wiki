# activitypub_max_image_attachments


Filters the maximum number of media attachments allowed in a comment.

## Auto-generated Example

```php
/**
 * Filters the maximum number of media attachments allowed in a comment.
 *
 * @param int        $max_media 
 * @param WP_Comment $item 
 * @return int The filtered value.
 */
function my_activitypub_max_image_attachments_callback( int $max_media, WP_Comment $item = null ) {
    // Your code here.
    return $max_media;
}
add_filter( 'activitypub_max_image_attachments', 'my_activitypub_max_image_attachments_callback' );
```

## Parameters

- *`int`* `$max_media` Maximum number of media attachments.
- *`WP_Comment`* `$item` The comment object.

## Files

- [includes/transformer/class-post.php:300](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L300)
```php
\apply_filters( 'activitypub_max_image_attachments', $max_media )
```

- [includes/transformer/class-comment.php:378](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L378)
```php
\apply_filters( 'activitypub_max_image_attachments', $max_media, $this->item )
```



[← All Hooks](Hooks)
