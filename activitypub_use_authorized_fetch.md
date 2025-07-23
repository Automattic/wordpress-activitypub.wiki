
Filters whether to use Authorized-Fetch.

## Auto-generated Example

```php
add_filter(
    'activitypub_use_authorized_fetch',
    function ( Activitypub\boolean $use_authorized_fetch ) {
        // Your code here
        return $use_authorized_fetch;
    }
);
```

## Parameters

- *`Activitypub\boolean`* `$use_authorized_fetch` True if Authorized-Fetch is enabled, false otherwise.

## Files

- [includes/functions.php:1425](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1425)
```php
apply_filters( 'activitypub_use_authorized_fetch', $use )
```



[Hooks](Hooks)
