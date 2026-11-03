
Filters whether an import is running.

## Auto-generated Example

```php
/**
 * Filters whether an import is running.
 *
 * @param bool $importing 
 * @return bool The filtered value.
 */
function my_activitypub_is_importing_callback( bool $importing ) {
    // Your code here.
    return $importing;
}
add_filter( 'activitypub_is_importing', 'my_activitypub_is_importing_callback' );
```

## Parameters

- *`bool`* `$importing` True while an import is running.

## Files

- [includes/functions.php:411](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L411)
```php
\apply_filters( 'activitypub_is_importing', $importing )
```



[← All Hooks](Hooks)
