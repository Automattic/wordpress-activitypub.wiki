
Hook into the image retrieval process. Before image retrieval.

## Auto-generated Example

```php
add_filter(
   'activitypub_get_image_pre',
    function(
        int $id,
        string
    ) {
        // Your code here.
        return $id;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$id` The attachment ID.
- `string` $image_size The image size to retrieve. Set to 'large' by default. Other variable names: `$image_size`

## Files

- [includes/transformer/class-base.php:579](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L579)
```php
\do_action( 'activitypub_get_image_pre', $id, $image_size )
```



[← All Hooks](Hooks)
