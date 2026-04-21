
Filter whether a post is publicly queryable via ActivityPub.

## Auto-generated Example

```php
/**
 * Filter whether a post is publicly queryable via ActivityPub.
 *
 * @param Activitypub\boolean $queryable 
 * @param WP_Post             $post 
 * @return Activitypub\boolean The filtered value.
 */
function my_activitypub_is_post_publicly_queryable_callback( Activitypub\boolean $queryable, WP_Post $post ) {
    // Your code here.
    return $queryable;
}
add_filter( 'activitypub_is_post_publicly_queryable', 'my_activitypub_is_post_publicly_queryable_callback', 10, 2 );
```

## Parameters

- *`Activitypub\boolean`* `$queryable` True if the post is publicly queryable, false otherwise.
- *`WP_Post`* `$post` The post object.

## Files

- [includes/functions-post.php:165](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-post.php#L165)
```php
\apply_filters( 'activitypub_is_post_publicly_queryable', $queryable, $post )
```



[← All Hooks](Hooks)
