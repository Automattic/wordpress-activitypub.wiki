
Filters the post content after it was transformed for ActivityPub.

## Auto-generated Example

```php
/**
 * Filters the post content after it was transformed for ActivityPub.
 *
 * @param string  $content 
 * @param WP_Post $post 
 * @return string The filtered content of the comment.
 */
function my_activitypub_the_content_callback( string $content, WP_Post $post ) {
    // Your code here.
    return $content;
}
add_filter( 'activitypub_the_content', 'my_activitypub_the_content_callback', 10, 2 );
```

## Parameters

- *`string`* `$content` The transformed post content.
- *`WP_Post`* `$post` The post object being transformed.

## Returns

`string` The filtered content of the comment.

## Files

- [includes/transformer/class-comment.php:166](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L166)
```php
\apply_filters( 'activitypub_the_content', $content, $comment )
```

- [includes/transformer/class-post.php:669](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L669)
```php
\apply_filters( 'activitypub_the_content', $content, $post )
```



[← All Hooks](Hooks)
