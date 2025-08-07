
Filters the content of an extra field.

## Auto-generated Example

```php
add_filter(
   'activitypub_extra_field_content',
    function(
        string $content,
        WP_Post $post
    ) {
        // Your code here.
        return $content;
    },
    10,
    2
);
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
