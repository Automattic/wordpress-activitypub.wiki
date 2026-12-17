
Filters the list of post types to hide comments for.

Comments on these post types are also closed, except for replies the inbox receives
and replies local users send, which are approved without moderation.

## Auto-generated Example

```php
/**
 * Filters the list of post types to hide comments for.
 * 
 * Comments on these post types are also closed, except for replies the inbox receives
 * and replies local users send, which are approved without moderation.
 *
 * @param Activitypub\string[] $post_types 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_hide_comments_for_callback( Activitypub\string[] $post_types ) {
    // Your code here.
    return $post_types;
}
add_filter( 'activitypub_hide_comments_for', 'my_activitypub_hide_comments_for_callback' );
```

## Parameters

- *`Activitypub\string[]`* `$post_types` Array of post type names to hide comments for.

## Files

- [includes/class-comment.php:1298](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-comment.php#L1298)
```php
\apply_filters( 'activitypub_hide_comments_for', $post_types )
```



[← All Hooks](Hooks)
