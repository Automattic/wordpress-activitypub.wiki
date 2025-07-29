
Filters the post content after it was transformed for ActivityPub.

## Auto-generated Example

```php
add_filter(
    'activitypub_the_content',
    function (
        string $content,
        WP_Comment $comment
    ) {
        // Your code here
        return $content;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$content` The content of the comment.
- *`WP_Comment`* `$comment` The comment object.

## Returns

`string` The filtered content of the comment.

## Files

- [includes/transformer/class-comment.php:155](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L155)
```php
\apply_filters( 'activitypub_the_content', $content, $comment )
```

- [includes/transformer/class-post.php:538](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L538)
```php
\apply_filters( 'activitypub_the_content', $content, $post )
```



[Hooks](Hooks)
