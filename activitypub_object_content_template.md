
Filters the template used to generate ActivityPub object content.

This filter allows developers to modify the template that determines how post
content is formatted in ActivityPub objects. The template can include special
shortcodes like [ap_title] and [ap_content] that are processed during content
generation.

## Auto-generated Example

```php
add_filter(
   'activitypub_object_content_template',
    function(
        string $template,
        WP_Post $item
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$template` The template string containing shortcodes.
- *`WP_Post`* `$item` The WordPress post object being transformed.

## Files

- [includes/transformer/class-post.php:939](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L939)
```php
apply_filters( 'activitypub_object_content_template', $template, $this->item )
```



[← All Hooks](Hooks)
