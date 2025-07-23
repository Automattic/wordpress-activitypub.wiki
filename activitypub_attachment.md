
Filter the attachment for a post.

## Auto-generated Example

```php
add_filter(
    'activitypub_attachment',
    function (
        array $attachment,
        int $id
    ) {
        // Your code here
        return $attachment;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$attachment` The attachment.
- *`int`* `$id` The attachment ID.

## Returns

`array` The filtered attachment.

## Files

- [includes/transformer/class-post.php:1058](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L1058)
```php
\apply_filters( 'activitypub_attachment', $attachment, $id )
```



[Hooks](Hooks)
