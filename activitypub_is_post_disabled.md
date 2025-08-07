
Allow plugins to disable posts for ActivityPub.

## Auto-generated Example

```php
add_filter(
   'activitypub_is_post_disabled',
    function(
        Activitypub\boolean $disabled,
        WP_Post $post
    ) {
        // Your code here.
        return $disabled;
    },
    10,
    2
);
```

## Parameters

- *`Activitypub\boolean`* `$disabled` True if the post is disabled, false otherwise.
- *`WP_Post`* `$post` The post object.

## Files

- [includes/functions.php:344](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L344)
```php
\apply_filters( 'activitypub_is_post_disabled', $disabled, $post )
```



[← All Hooks](Hooks)
