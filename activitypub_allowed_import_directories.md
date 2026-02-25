
Filters the allowed directories for local file imports.

## Auto-generated Example

```php
/**
 * Filters the allowed directories for local file imports.
 *
 * @param Activitypub\string[] $allowed_dirs 
 * @param string               $file_path 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_allowed_import_directories_callback( Activitypub\string[] $allowed_dirs, string $file_path ) {
    // Your code here.
    return $allowed_dirs;
}
add_filter( 'activitypub_allowed_import_directories', 'my_activitypub_allowed_import_directories_callback', 10, 2 );
```

## Parameters

- *`Activitypub\string[]`* `$allowed_dirs` Array of allowed directory paths.
- *`string`* `$file_path` The file path being validated.

## Files

- [includes/class-attachments.php:362](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-attachments.php#L362)
```php
\apply_filters( 'activitypub_allowed_import_directories', $allowed_dirs, $file_path )
```



[← All Hooks](Hooks)
