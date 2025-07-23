
Filter the post data before inserting it into the database.

## Auto-generated Example

```php
add_filter(
    'activitypub_import_mastodon_post_data',
    function (
        array $post_data,
        Activitypub\object $post
    ) {
        // Your code here
        return $post_data;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$post_data` The post data to be inserted.
- *`Activitypub\object`* `$post` The Mastodon Create activity.

## Files

- [includes/wp-admin/import/class-mastodon.php:318](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/import/class-mastodon.php#L318)
```php
\apply_filters( 'activitypub_import_mastodon_post_data', $post_data, $post )
```



[Hooks](Hooks)
