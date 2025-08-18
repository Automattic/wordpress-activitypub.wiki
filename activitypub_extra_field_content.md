# activitypub_extra_field_content


Filters the content of an extra field.

## Auto-generated Example

```php
/**
 * Filters the content of an extra field.
 *
 * @param string  $content 
 * @param WP_Post $post 
 * @return string The filtered value.
 */
function my_activitypub_extra_field_content_callback( string $content, WP_Post $post ) {
    // Your code here.
    return $content;
}
add_filter( 'activitypub_extra_field_content', 'my_activitypub_extra_field_content_callback', 10, 2 );
```

## Parameters

- *`string`* `$content` The content.
- *`WP_Post`* `$post` The post.

## Files

- [includes/collection/class-extra-fields.php:95](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-extra-fields.php#L95)
```php
\apply_filters( 'activitypub_extra_field_content', $content, $post )
```



[← All Hooks](Hooks)
