# activitypub_use_authorized_fetch


Filters whether to use Authorized-Fetch.

## Auto-generated Example

```php
/**
 * Filters whether to use Authorized-Fetch.
 *
 * @param Activitypub\boolean $use_authorized_fetch 
 * @return Activitypub\boolean The filtered value.
 */
function my_activitypub_use_authorized_fetch_callback( Activitypub\boolean $use_authorized_fetch ) {
    // Your code here.
    return $use_authorized_fetch;
}
add_filter( 'activitypub_use_authorized_fetch', 'my_activitypub_use_authorized_fetch_callback' );
```

## Parameters

- *`Activitypub\boolean`* `$use_authorized_fetch` True if Authorized-Fetch is enabled, false otherwise.

## Files

- [includes/functions.php:1431](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1431)
```php
apply_filters( 'activitypub_use_authorized_fetch', $use )
```



[← All Hooks](Hooks)
