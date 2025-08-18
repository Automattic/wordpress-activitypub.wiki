# filter_media_by_object_type


Filter the object type for media attachments.

## Auto-generated Example

```php
/**
 * Filter the object type for media attachments.
 *
 * @param string  $type 
 * @param WP_Post $item 
 * @return string The filtered object type.
 */
function my_filter_media_by_object_type_callback( string $type, WP_Post $item ) {
    // Your code here.
    return $type;
}
add_filter( 'filter_media_by_object_type', 'my_filter_media_by_object_type_callback', 10, 2 );
```

## Parameters

- *`string`* `$type` The object type.
- *`WP_Post`* `$item` The post object.

## Returns

`string` The filtered object type.

## Files

- [includes/transformer/class-post.php:872](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L872)
```php
\apply_filters( 'filter_media_by_object_type', \strtolower( $type ), $item )
```



[← All Hooks](Hooks)
