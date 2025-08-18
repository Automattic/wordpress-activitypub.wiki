# activitypub_is_blog_public


Filter whether the blog is public.

## Auto-generated Example

```php
/**
 * Filter whether the blog is public.
 *
 * @param bool $public 
 * @return bool The filtered value.
 */
function my_activitypub_is_blog_public_callback( bool $public ) {
    // Your code here.
    return $public;
}
add_filter( 'activitypub_is_blog_public', 'my_activitypub_is_blog_public_callback' );
```

## Parameters

- *`bool`* `$public` Whether the blog is public.

## Files

- [includes/functions.php:517](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L517)
```php
apply_filters( 'activitypub_is_blog_public', \get_option( 'blog_public', 1 ) )
```



[← All Hooks](Hooks)
