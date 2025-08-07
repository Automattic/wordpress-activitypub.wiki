
Filter the attachment for a post.

## Auto-generated Example

```php
add_filter(
   'activitypub_attachment',
    function(
        array $attachment,
        int $id
    ) {
        // Your code here.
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

- [includes/transformer/class-base.php:561](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L561)
```php
\apply_filters( 'activitypub_attachment', $attachment, $id )
```



[← All Hooks](Hooks)
