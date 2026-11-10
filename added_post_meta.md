
Fires when post meta is added.

## Auto-generated Example

```php
/**
 * Fires when post meta is added.
 *
 * @param int    $meta_id 
 * @param int    $object_id 
 * @param string $meta_key 
 * @param mixed  $meta_value 
 */
function my_added_post_meta_callback( int $meta_id, int $object_id = null, string $meta_key = null, mixed $meta_value = null ) {
    // Your code here.
}
add_action( 'added_post_meta', 'my_added_post_meta_callback' );
```

## Parameters

- *`int`* `$meta_id` ID of the metadata entry.
- *`int`* `$object_id` Post ID.
- *`string`* `$meta_key` Metadata key.
- *`mixed`* `$meta_value` Metadata value.

## Files

- [includes/class-migration.php:1097](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-migration.php#L1097)
```php
\do_action( 'added_post_meta', ...$meta )
```



[← All Hooks](Hooks)
