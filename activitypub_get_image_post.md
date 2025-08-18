# activitypub_get_image_post


Hook into the image retrieval process. After image retrieval.

## Auto-generated Example

```php
/**
 * Hook into the image retrieval process. After image retrieval.
 *
 * @param int $id 
 * @param mixed $string 
 * @return int The filtered value.
 */
function my_activitypub_get_image_post_callback( int $id, string ) {
    // Your code here.
    return $id;
}
add_filter( 'activitypub_get_image_post', 'my_activitypub_get_image_post_callback', 10, 2 );
```

## Parameters

- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-base.php:589](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L589)
```php
\do_action( 'activitypub_get_image_post', $id, $image_size )
```



[← All Hooks](Hooks)
