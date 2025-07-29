
Allow plugins to mark WordPress objects as federated.

## Auto-generated Example

```php
add_filter(
   'activitypub_mark_wp_object_as_federated',
    'my_activitypub_mark_wp_object_as_federated_callback'
);

function my_activitypub_mark_wp_object_as_federated_callback( WP_Comment|\WP_Post $wp_object ) {
    // Your code here.
    return $wp_object;
}
```

## Parameters

- *`WP_Comment|\WP_Post`* `$wp_object` The WordPress object.

## Files

- [includes/functions.php:817](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L817)
```php
\apply_filters( 'activitypub_mark_wp_object_as_federated', $wp_object )
```



[← All Hooks](Hooks)
