
Filters the maximum number of media attachments allowed in a post.

Despite the name suggesting only images, this filter controls the maximum number
of all media attachments (images, audio, and video) that can be included in an
ActivityPub post. The name is maintained for backwards compatibility.

## Auto-generated Example

```php
add_filter(
    'activitypub_max_image_attachments',
    function (
        int $max_media,
        WP_Comment $item
    ) {
        // Your code here
        return $max_media;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$max_media` Maximum number of media attachments.
- *`WP_Comment`* `$item` The comment object.

## Files

- [includes/transformer/class-comment.php:378](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L378)
```php
\apply_filters( 'activitypub_max_image_attachments', $max_media, $this->item )
```

- [includes/transformer/class-post.php:302](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L302)
```php
\apply_filters( 'activitypub_max_image_attachments', $max_media )
```



[Hooks](Hooks)
