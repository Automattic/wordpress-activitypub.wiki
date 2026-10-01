
Allow plugins to mark WordPress objects as federated.

## Auto-generated Example

```php
/**
 * Allow plugins to mark WordPress objects as federated.
 *
 * @param WP_Comment|\WP_Post $wp_object 
 */
function my_activitypub_mark_wp_object_as_federated_callback( WP_Comment|\WP_Post $wp_object ) {
    // Your code here.
}
add_action( 'activitypub_mark_wp_object_as_federated', 'my_activitypub_mark_wp_object_as_federated_callback' );
```

## Parameters

- *`WP_Comment|\WP_Post`* `$wp_object` The WordPress object.

## Files

- [includes/functions-federation.php:40](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-federation.php#L40)
```php
\do_action( 'activitypub_mark_wp_object_as_federated', $wp_object )
```



[← All Hooks](Hooks)
