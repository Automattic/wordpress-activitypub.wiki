
Allow plugins to get the federation state of a WordPress object.

## Auto-generated Example

```php
/**
 * Allow plugins to get the federation state of a WordPress object.
 *
 * @param false               $state 
 * @param WP_Comment|\WP_Post $wp_object 
 * @return false The filtered value.
 */
function my_activitypub_get_wp_object_state_callback( false $state, WP_Comment|\WP_Post $wp_object ) {
    // Your code here.
    return $state;
}
add_filter( 'activitypub_get_wp_object_state', 'my_activitypub_get_wp_object_state_callback', 10, 2 );
```

## Parameters

- *`false`* `$state` The state of the object.
- *`WP_Comment|\WP_Post`* `$wp_object` The WordPress object.

## Files

- [includes/functions-federation.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-federation.php#L74)
```php
\apply_filters( 'activitypub_get_wp_object_state', false, $wp_object )
```



[← All Hooks](Hooks)
