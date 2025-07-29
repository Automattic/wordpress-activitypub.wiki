
Filter the attachment for a post.

## Auto-generated Example

```php
add_filter(
   'activitypub_attachment',
    'my_activitypub_attachment_callback',
    10,
    2
);

function my_activitypub_attachment_callback(
    array $attachment,
    int $id
) {
    // Your code here.
    return $attachment;
}
```

## Parameters

- *`array`* `$attachment` The attachment.
- *`int`* `$id` The attachment ID.

## Returns

`array` The filtered attachment.

## Files

- [includes/transformer/class-base.php:561](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L561)
```php
\apply_filters( 'activitypub_attachment', $attachment, $id )
```



[← All Hooks](Hooks)
