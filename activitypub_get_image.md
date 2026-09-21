
Filter the image URL returned for each post.

## Auto-generated Example

```php
/**
 * Filter the image URL returned for each post.
 *
 * @param array|false $thumbnail 
 * @param int         $id 
 * @param mixed $string 
 * @return array|false The filtered value.
 */
function my_activitypub_get_image_callback( array|false $thumbnail, int $id, string ) {
    // Your code here.
    return $thumbnail;
}
add_filter( 'activitypub_get_image', 'my_activitypub_get_image_callback', 10, 3 );
```

## Parameters

- *`array|false`* `$thumbnail` The image URL, or false if no image is available.
- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-base.php:542](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L542)
```php
\apply_filters( 'activitypub_get_image', $this->get_attachment_image_src( $id, $image_size ), $id, $image_size )
```

- [includes/transformer/class-post.php:317](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L317)
```php
\apply_filters(
			'activitypub_get_image',
			$this->get_attachment_image_src( $id, $image_size ),
			$id,
			$image_size
		)
```

- [includes/transformer/class-post.php:385](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L385)
```php
\apply_filters(
			'activitypub_get_image',
			$this->get_attachment_image_src( $id, $image_size ),
			$id,
			$image_size
		)
```



[← All Hooks](Hooks)
