
Filter to enable automatically moving Fediverse accounts when the domain changes.

## Auto-generated Example

```php
add_filter(
   'activitypub_enable_primary_domain_moves',
    'my_activitypub_enable_primary_domain_moves_callback'
);

function my_activitypub_enable_primary_domain_moves_callback( bool $domain_moves_enabled ) {
    // Your code here.
    return $domain_moves_enabled;
}
```

## Parameters

- *`bool`* `$domain_moves_enabled` Whether domain moves are enabled.

## Files

- [includes/class-move.php:32](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-move.php#L32)
```php
apply_filters( 'activitypub_enable_primary_domain_moves', false )
```



[← All Hooks](Hooks)
