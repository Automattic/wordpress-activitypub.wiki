
Filters the ActivityPub app loader module dependencies.

## Auto-generated Example

```php
/**
 * Filters the ActivityPub app loader module dependencies.
 *
 * @param array $dependencies 
 * @param array $routes 
 * @return array The filtered value.
 */
function my_activitypub_app_boot_dependencies_callback( array $dependencies, array $routes ) {
    // Your code here.
    return $dependencies;
}
add_filter( 'activitypub_app_boot_dependencies', 'my_activitypub_app_boot_dependencies_callback', 10, 2 );
```

## Parameters

- *`array`* `$dependencies` Script module dependencies.
- *`array`* `$routes` Route definitions.

## Files

- [includes/wp-admin/class-app.php:358](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-app.php#L358)
```php
\apply_filters( 'activitypub_app_boot_dependencies', $dependencies, $routes )
```



[← All Hooks](Hooks)
