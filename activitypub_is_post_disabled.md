# activitypub_is_post_disabled


Allow plugins to disable posts for ActivityPub.

## Auto-generated Example

```php
/**
 * Allow plugins to disable posts for ActivityPub.
 *
 * @param Activitypub\boolean $disabled 
 * @param WP_Post             $post 
 * @return Activitypub\boolean The filtered value.
 */
function my_activitypub_is_post_disabled_callback( Activitypub\boolean $disabled, WP_Post $post ) {
    // Your code here.
    return $disabled;
}
add_filter( 'activitypub_is_post_disabled', 'my_activitypub_is_post_disabled_callback', 10, 2 );
```

## Parameters

- *`Activitypub\boolean`* `$disabled` True if the post is disabled, false otherwise.
- *`WP_Post`* `$post` The post object.

## Files

- [includes/functions.php:344](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L344)
```php
\apply_filters( 'activitypub_is_post_disabled', $disabled, $post )
```



[← All Hooks](Hooks)
