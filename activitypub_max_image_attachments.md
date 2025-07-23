
Filters the maximum number of media attachments allowed in a post.

Despite the name suggesting only images, this filter controls the maximum number
of all media attachments (images, audio, and video) that can be included in an
ActivityPub post. The name is maintained for backwards compatibility.

## Auto-generated Example

```php
add_filter(
    'activitypub_max_image_attachments',
    function ( int $max_media ) {
        // Your code here
        return $max_media;
    }
);
```

## Parameters

- *`int`* `$max_media` Maximum number of media attachments. Default ACTIVITYPUB_MAX_IMAGE_ATTACHMENTS.

## Files

- [includes/transformer/class-post.php:302](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L302)
```php
\apply_filters( 'activitypub_max_image_attachments', $max_media )
```



[Hooks](Hooks)
