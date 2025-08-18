# activitypub_image_src


Filter the image source URL.

This can be used to modify the image source URL before it is used to
determine the attachment ID.

## Auto-generated Example

```php
/**
 * Filter the image source URL.
 * 
 * This can be used to modify the image source URL before it is used to
 * determine the attachment ID.
 *
 * @param string $src 
 * @return string The filtered value.
 */
function my_activitypub_image_src_callback( string $src ) {
    // Your code here.
    return $src;
}
add_filter( 'activitypub_image_src', 'my_activitypub_image_src_callback' );
```

## Parameters

- *`string`* `$src` The image source URL.

## Files

- [includes/transformer/class-base.php:430](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L430)
```php
\apply_filters( 'activitypub_image_src', $tags->get_attribute( 'src' ) )
```



[← All Hooks](Hooks)
