
Filters the visibility of a post.

- ACTIVITYPUB_CONTENT_VISIBILITY_PUBLIC
- ACTIVITYPUB_CONTENT_VISIBILITY_QUIET_PUBLIC
- ACTIVITYPUB_CONTENT_VISIBILITY_PRIVATE
- ACTIVITYPUB_CONTENT_VISIBILITY_LOCAL

## Auto-generated Example

```php
/**
 * Filters the visibility of a post.
 * 
 * - ACTIVITYPUB_CONTENT_VISIBILITY_PUBLIC
 * - ACTIVITYPUB_CONTENT_VISIBILITY_QUIET_PUBLIC
 * - ACTIVITYPUB_CONTENT_VISIBILITY_PRIVATE
 * - ACTIVITYPUB_CONTENT_VISIBILITY_LOCAL.
 *
 * @param string  $_visibility 
 * @param WP_Post $post 
 * @return string The filtered value.
 */
function my_activitypub_content_visibility_callback( string $_visibility, WP_Post $post ) {
    // Your code here.
    return $_visibility;
}
add_filter( 'activitypub_content_visibility', 'my_activitypub_content_visibility_callback', 10, 2 );
```

## Parameters

- *`string`* `$_visibility` The visibility of the post. Possible values are:
- *`WP_Post`* `$post` The post object.

## Files

- [includes/functions-post.php:284](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-post.php#L284)
```php
\apply_filters( 'activitypub_content_visibility', $_visibility, $post )
```



[← All Hooks](Hooks)
