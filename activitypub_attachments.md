
Filter the attachments for a post.

## Auto-generated Example

```php
add_filter(
    'activitypub_attachments',
    function (
        array $attachments,
        WP_Post $item
    ) {
        // Your code here
        return $attachments;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$attachments` The attachments.
- *`WP_Post`* `$item` The post object.

## Returns

`array` The filtered attachments.

## Files

- [includes/transformer/class-post.php:352](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L352)
```php
\apply_filters( 'activitypub_attachments', $attachments, $this->item )
```



[Hooks](Hooks)
