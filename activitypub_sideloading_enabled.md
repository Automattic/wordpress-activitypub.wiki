
Filters whether direct file sideloading is enabled.

## Auto-generated Example

```php
/**
 * Filters whether direct file sideloading is enabled.
 *
 * @param bool $enabled 
 * @return bool The filtered value.
 */
function my_activitypub_sideloading_enabled_callback( bool $enabled ) {
    // Your code here.
    return $enabled;
}
add_filter( 'activitypub_sideloading_enabled', 'my_activitypub_sideloading_enabled_callback' );
```

## Parameters

- *`bool`* `$enabled` Whether sideloading is enabled. Default true.

## Files

- [includes/class-attachments.php:289](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-attachments.php#L289)
```php
\apply_filters( 'activitypub_sideloading_enabled', true )
```



[← All Hooks](Hooks)
