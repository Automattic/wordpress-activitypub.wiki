
Filters the visibility of a post.

- 'public': Post is public and federated.
- 'quiet_public': Post is public but not federated.
- 'local': Post is only visible locally.

## Auto-generated Example

```php
add_filter(
   'activitypub_content_visibility',
    function(
        string $_visibility,
        WP_Post $post
    ) {
        // Your code here.
        return $_visibility;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$_visibility` The visibility of the post. Possible values are:
- *`WP_Post`* `$post` The post object.

## Files

- [includes/functions.php:1358](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1358)
```php
\apply_filters( 'activitypub_content_visibility', $_visibility, $post )
```



[← All Hooks](Hooks)
