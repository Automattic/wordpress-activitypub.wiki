
Filters the rel attribute for ActivityPub links.

## Auto-generated Example

```php
add_filter(
   'activitypub_link_rel',
    'my_activitypub_link_rel_callback'
);

function my_activitypub_link_rel_callback( string string ) {
    // Your code here.
    return string;
}
```

## Parameters

- *`string`* `string` $rel The rel attribute string. Default 'nofollow noopener noreferrer'. Other variable names: `$nofollow_noopener_noreferrer`

## Files

- [includes/class-link.php:117](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-link.php#L117)
```php
apply_filters( 'activitypub_link_rel', 'nofollow noopener noreferrer' )
```



[← All Hooks](Hooks)
