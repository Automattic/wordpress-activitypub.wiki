
Hook into the image retrieval process. Before image retrieval.

## Auto-generated Example

```php
/**
 * Hook into the image retrieval process. Before image retrieval.
 *
 * @param int $id 
 * @param mixed $string 
 */
function my_activitypub_get_image_pre_callback( int $id, string ) {
    // Your code here.
}
add_action( 'activitypub_get_image_pre', 'my_activitypub_get_image_pre_callback', 10, 2 );
```

## Parameters

- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-base.php:639](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L639)
```php
\do_action( 'activitypub_get_image_pre', $id, $image_size )
```



[← All Hooks](Hooks)
