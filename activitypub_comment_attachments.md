
Filter the attachments for a comment.

## Auto-generated Example

```php
add_filter(
   'activitypub_comment_attachments',
    'my_activitypub_comment_attachments_callback',
    10,
    2
);

function my_activitypub_comment_attachments_callback(
    array $attachments,
    WP_Comment $item
) {
    // Your code here.
    return $attachments;
}
```

## Parameters

- *`array`* `$attachments` The attachments.
- *`WP_Comment`* `$item` The comment object.

## Returns

`array` The filtered attachments.

## Files

- [includes/transformer/class-comment.php:416](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L416)
```php
\apply_filters( 'activitypub_comment_attachments', $attachments, $this->item )
```



[← All Hooks](Hooks)
