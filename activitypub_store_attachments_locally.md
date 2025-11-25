
Filters whether to store attachments locally for incoming ActivityPub posts.

Allows plugins or users to disable local storage of attachments from
incoming ActivityPub posts. When disabled, attachments won't be downloaded
and stored locally, which can be useful for users with limited webspace.

## Auto-generated Example

```php
/**
 * Filters whether to store attachments locally for incoming ActivityPub posts.
 * 
 * Allows plugins or users to disable local storage of attachments from
 * incoming ActivityPub posts. When disabled, attachments won't be downloaded
 * and stored locally, which can be useful for users with limited webspace.
 *
 * @param bool  $store_locally 
 * @param array $activity_object 
 * @param int   $post_id 
 * @return bool The filtered value.
 */
function my_activitypub_store_attachments_locally_callback( bool $store_locally, array $activity_object, int $post_id ) {
    // Your code here.
    return $store_locally;
}
add_filter( 'activitypub_store_attachments_locally', 'my_activitypub_store_attachments_locally_callback', 10, 3 );
```

## Parameters

- *`bool`* `$store_locally` Whether to store attachments locally. Default true.
- *`array`* `$activity_object` The ActivityPub activity object.
- *`int`* `$post_id` The post ID.

## Files

- [includes/collection/class-posts.php:325](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-posts.php#L325)
```php
\apply_filters( 'activitypub_store_attachments_locally', true, $activity_object, $post_id )
```



[← All Hooks](Hooks)
