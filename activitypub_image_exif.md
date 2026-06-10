
Filter the EXIF data for an image attachment.

## Auto-generated Example

```php
/**
 * Filter the EXIF data for an image attachment.
 *
 * @param array $exif_data 
 * @param array $image_meta 
 * @param int   $attachment_id 
 * @return array The filtered EXIF data array.
 */
function my_activitypub_image_exif_callback( array $exif_data, array $image_meta, int $attachment_id ) {
    // Your code here.
    return $exif_data;
}
add_filter( 'activitypub_image_exif', 'my_activitypub_image_exif_callback', 10, 3 );
```

## Parameters

- *`array`* `$exif_data` Array of PropertyValue objects for Schema.org exifData.
- *`array`* `$image_meta` The WordPress image_meta array.
- *`int`* `$attachment_id` The attachment ID.

## Returns

`array` The filtered EXIF data array.

## Files

- [includes/transformer/class-base.php:708](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L708)
```php
\apply_filters( 'activitypub_image_exif', $exif_data, $image_meta, $attachment_id )
```



[← All Hooks](Hooks)
