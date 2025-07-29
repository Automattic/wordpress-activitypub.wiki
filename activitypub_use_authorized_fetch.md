
Filters whether to use Authorized-Fetch.

## Auto-generated Example

```php
add_filter(
   'activitypub_use_authorized_fetch',
    'my_activitypub_use_authorized_fetch_callback'
);

function my_activitypub_use_authorized_fetch_callback( Activitypub\boolean $use_authorized_fetch ) {
    // Your code here.
    return $use_authorized_fetch;
}
```

## Parameters

- *`Activitypub\boolean`* `$use_authorized_fetch` True if Authorized-Fetch is enabled, false otherwise.

## Files

- [includes/functions.php:1423](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1423)
```php
apply_filters( 'activitypub_use_authorized_fetch', $use )
```



[← All Hooks](Hooks)
