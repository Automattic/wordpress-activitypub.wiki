
Fires when post meta is added.

## Auto-generated Example

```php
/**
 * Fires when post meta is added.
 *
 * @param int               $meta_id 
 * @param int               $object_id 
 * @param string            $meta_key 
 * @param Activitypub\mixed $meta_value 
 * @return int The filtered value.
 */
function my_added_post_meta_callback( int $meta_id, int $object_id = null, string $meta_key = null, Activitypub\mixed $meta_value = null ) {
    // Your code here.
    return $meta_id;
}
add_filter( 'added_post_meta', 'my_added_post_meta_callback' );
```

## Parameters

- *`int`* `$meta_id` ID of the metadata entry.
- *`int`* `$object_id` Post ID.
- *`string`* `$meta_key` Metadata key.
- *`Activitypub\mixed`* `$meta_value` Metadata value.

## Files

- [includes/class-migration.php:1051](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-migration.php#L1051)
```php
\do_action( 'added_post_meta', ...$meta )
```



[← All Hooks](Hooks)
