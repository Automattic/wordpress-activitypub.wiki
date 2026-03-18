## Auto-generated Example

```php
/**
 * Callback function for the 'rest_activitypub_outbox_activity_types' filter.
 *
 * @param array $string_list 
 * @return array The filtered value.
 */
function my_rest_activitypub_outbox_activity_types_callback( array $string_list ) {
    // Your code here.
    return $string_list;
}
add_filter( 'rest_activitypub_outbox_activity_types', 'my_rest_activitypub_outbox_activity_types_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/collection/class-outbox.php:437](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-outbox.php#L437)
```php
\apply_filters( 'rest_activitypub_outbox_activity_types', array( 'Announce', 'Create', 'Like', 'Update' ) )
```



[← All Hooks](Hooks)
