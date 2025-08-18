# activitypub_before_get_content


Provides an action hook so plugins can add their own hooks/filters before AP content is generated.

Example: if a plugin adds a filter to `the_content` to add a button to the end of posts, it can also remove that filter here.

## Auto-generated Example

```php
/**
 * Provides an action hook so plugins can add their own hooks/filters before AP content is generated.
 * 
 * Example: if a plugin adds a filter to `the_content` to add a button to the end of posts, it can also remove that filter here.
 *
 * @param WP_Post $post 
 * @return WP_Post The filtered value.
 */
function my_activitypub_before_get_content_callback( WP_Post $post ) {
    // Your code here.
    return $post;
}
add_filter( 'activitypub_before_get_content', 'my_activitypub_before_get_content_callback' );
```

## Parameters

- *`WP_Post`* `$post` The post object.

## Files

- [includes/transformer/class-post.php:507](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L507)
```php
\do_action( 'activitypub_before_get_content', $post )
```



[← All Hooks](Hooks)
