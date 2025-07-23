
Hook into the image retrieval process. Before image retrieval.

## Auto-generated Example

```php
add_action(
    'activitypub_get_image_pre',
    function (
        int $id,
        string
    ) {
        // Your code here
    },
    10,
    2
);
```

## Parameters

- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-post.php:1076](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L1076)
```php
do_action( 'activitypub_get_image_pre', $id, $image_size )
```



[Hooks](Hooks)
