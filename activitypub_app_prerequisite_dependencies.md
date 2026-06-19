
Filters the ActivityPub app prerequisite script dependencies.

## Auto-generated Example

```php
/**
 * Filters the ActivityPub app prerequisite script dependencies.
 *
 * @param array $dependencies 
 * @param array $boot_asset 
 * @return array The filtered value.
 */
function my_activitypub_app_prerequisite_dependencies_callback( array $dependencies, array $boot_asset ) {
    // Your code here.
    return $dependencies;
}
add_filter( 'activitypub_app_prerequisite_dependencies', 'my_activitypub_app_prerequisite_dependencies_callback', 10, 2 );
```

## Parameters

- *`array`* `$dependencies` Script handles.
- *`array`* `$boot_asset` Core boot module asset metadata.

## Files

- [includes/wp-admin/class-app.php:163](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-app.php#L163)
```php
\apply_filters(
			'activitypub_app_prerequisite_dependencies',
			\array_values( \array_unique( $dependencies ) ),
			$boot_asset
		)
```



[← All Hooks](Hooks)
