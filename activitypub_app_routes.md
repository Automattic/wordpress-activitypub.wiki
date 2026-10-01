
Filters the ActivityPub app route registry.

## Auto-generated Example

```php
/**
 * Filters the ActivityPub app route registry.
 *
 * @param array $routes 
 * @return array The filtered value.
 */
function my_activitypub_app_routes_callback( array $routes ) {
    // Your code here.
    return $routes;
}
add_filter( 'activitypub_app_routes', 'my_activitypub_app_routes_callback' );
```

## Parameters

- *`array`* `$routes` Route definitions.

## Files

- [includes/wp-admin/class-app.php:250](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-app.php#L250)
```php
\apply_filters( 'activitypub_app_routes', $routes )
```



[← All Hooks](Hooks)
