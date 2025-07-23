
Filter the image URL returned for each post.

## Auto-generated Example

```php
add_filter(
    'activitypub_get_image',
    function (
        array|false $thumbnail,
        int $id,
        string
    ) {
        // Your code here
        return $thumbnail;
    },
    10,
    3
);
```

## Parameters

- *`array|false`* `$thumbnail` The image URL, or false if no image is available.
- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-post.php:190](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L190)
```php
apply_filters(
			'activitypub_get_image',
			$this->get_wordpress_attachment( $id, $image_size ),
			$id,
			$image_size
		)
```

- [includes/transformer/class-post.php:246](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L246)
```php
apply_filters(
			'activitypub_get_image',
			$this->get_wordpress_attachment( $id, $image_size ),
			$id,
			$image_size
		)
```

- [includes/transformer/class-post.php:1001](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L1001)
```php
apply_filters(
					'activitypub_get_image',
					$this->get_wordpress_attachment( $id, $image_size ),
					$id,
					$image_size
				)
```



[Hooks](Hooks)
