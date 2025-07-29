
Fires when the system has to be migrated.

## Auto-generated Example

```php
add_filter(
   'activitypub_migrate',
    'my_activitypub_migrate_callback',
    10,
    2
);

function my_activitypub_migrate_callback(
    string $version_from_db,
    string $target_version
) {
    // Your code here.
    return $version_from_db;
}
```

## Parameters

- *`string`* `$version_from_db` The version from which to migrate.
- *`string`* `$target_version` The target version to migrate to.

## Files

- [includes/class-migration.php:223](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-migration.php#L223)
```php
\do_action( 'activitypub_migrate', $version_from_db, ACTIVITYPUB_PLUGIN_VERSION )
```



[← All Hooks](Hooks)
