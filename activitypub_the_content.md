# activitypub_the_content


Filter the content of the comment.

## Auto-generated Example

```php
/**
 * Filter the content of the comment.
 *
 * @param string     $content 
 * @param WP_Comment $comment 
 * @return string The filtered value.
 */
function my_activitypub_the_content_callback( string $content, WP_Comment $comment ) {
    // Your code here.
    return $content;
}
add_filter( 'activitypub_the_content', 'my_activitypub_the_content_callback', 10, 2 );
```

## Parameters

- *`string`* `$content` The content of the comment.
- *`WP_Comment`* `$comment` The comment object.

## Files

- [includes/transformer/class-post.php:538](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L538)
```php
\apply_filters( 'activitypub_the_content', $content, $post )
```

- [includes/transformer/class-comment.php:155](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L155)
```php
\apply_filters( 'activitypub_the_content', $content, $comment )
```



[← All Hooks](Hooks)
