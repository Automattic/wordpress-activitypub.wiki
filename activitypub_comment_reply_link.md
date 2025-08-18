# activitypub_comment_reply_link


Filters the HTML markup for the ActivityPub remote comment reply container.

## Auto-generated Example

```php
/**
 * Filters the HTML markup for the ActivityPub remote comment reply container.
 *
 * @param string $block 
 * @return string The filtered value.
 */
function my_activitypub_comment_reply_link_callback( string $block ) {
    // Your code here.
    return $block;
}
add_filter( 'activitypub_comment_reply_link', 'my_activitypub_comment_reply_link_callback' );
```

## Parameters

- *`string`* `$block` The HTML markup for the remote reply container.

## Files

- [includes/class-comment.php:95](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-comment.php#L95)
```php
\apply_filters( 'activitypub_comment_reply_link', $block )
```



[← All Hooks](Hooks)
