# activitypub_mark_wp_object_as_federated


Allow plugins to mark WordPress objects as federated.

## Auto-generated Example

```php
/**
 * Allow plugins to mark WordPress objects as federated.
 *
 * @param WP_Comment|\WP_Post $wp_object 
 * @return WP_Comment|\WP_Post The filtered value.
 */
function my_activitypub_mark_wp_object_as_federated_callback( WP_Comment|\WP_Post $wp_object ) {
    // Your code here.
    return $wp_object;
}
add_filter( 'activitypub_mark_wp_object_as_federated', 'my_activitypub_mark_wp_object_as_federated_callback' );
```

## Parameters

- *`WP_Comment|\WP_Post`* `$wp_object` The WordPress object.

## Files

- [includes/functions.php:821](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L821)
```php
\apply_filters( 'activitypub_mark_wp_object_as_federated', $wp_object )
```



[← All Hooks](Hooks)
