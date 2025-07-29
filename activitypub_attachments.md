
Filter the attachments for a post.

## Auto-generated Example

```php
add_filter(
   'activitypub_attachments',
    'my_activitypub_attachments_callback',
    10,
    2
);

function my_activitypub_attachments_callback(
    array $attachments,
    WP_Post $item
) {
    // Your code here.
    return $attachments;
}
```

## Parameters

- *`array`* `$attachments` The attachments.
- *`WP_Post`* `$item` The post object.

## Returns

`array` The filtered attachments.

## Files

- [includes/transformer/class-post.php:350](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L350)
```php
\apply_filters( 'activitypub_attachments', $attachments, $this->item )
```



[← All Hooks](Hooks)
