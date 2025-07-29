
Allow plugins to get the description of a post type.

## Auto-generated Example

```php
add_filter(
   'activitypub_post_type_description',
    'my_activitypub_post_type_description_callback',
    10,
    3
);

function my_activitypub_post_type_description_callback(
    string $description,
    string $post_type_name,
    WP_Post_Type $post_type
) {
    // Your code here.
    return $description;
}
```

## Parameters

- *`string`* `$description` The description of the post type.
- *`string`* `$post_type_name` The post type name.
- *`WP_Post_Type`* `$post_type` The post type object.

## Files

- [includes/functions.php:878](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L878)
```php
apply_filters( 'activitypub_post_type_description', $description, $post_type->name, $post_type )
```



[← All Hooks](Hooks)
