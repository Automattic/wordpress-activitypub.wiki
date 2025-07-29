
Filters the post content after it was transformed for ActivityPub.

## Auto-generated Example

```php
add_filter(
   'activitypub_the_content',
    'my_activitypub_the_content_callback',
    10,
    2
);

function my_activitypub_the_content_callback(
    string $content,
    WP_Post $post
) {
    // Your code here.
    return $content;
}
```

## Parameters

- *`string`* `$content` The transformed post content.
- *`WP_Post`* `$post` The post object being transformed.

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



[← All Hooks](Hooks)
