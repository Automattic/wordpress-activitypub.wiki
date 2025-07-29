
Filter the attachment IDs for a comment.

## Auto-generated Example

```php
add_filter(
   'activitypub_comment_attachment_ids',
    'my_activitypub_comment_attachment_ids_callback',
    10,
    2
);

function my_activitypub_comment_attachment_ids_callback(
    array $media,
    WP_Comment $item
) {
    // Your code here.
    return $media;
}
```

## Parameters

- *`array`* `$media` The media array.
- *`WP_Comment`* `$item` The comment object.

## Returns

`array` The filtered attachment IDs.

## Files

- [includes/transformer/class-comment.php:403](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L403)
```php
\apply_filters( 'activitypub_comment_attachment_ids', $media, $this->item )
```



[← All Hooks](Hooks)
