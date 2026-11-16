
Filters the rel attribute for ActivityPub links.

## Auto-generated Example

```php
/**
 * Filters the rel attribute for ActivityPub links.
 *
 * @param string $string 
 * @return string The filtered value.
 */
function my_activitypub_link_rel_callback( string string ) {
    // Your code here.
    return string;
}
add_filter( 'activitypub_link_rel', 'my_activitypub_link_rel_callback' );
```

## Parameters

- *`string`* `string` $rel The rel attribute string. Default 'nofollow noopener noreferrer'. Other variable names: `$nofollow_noopener_noreferrer`

## Files

- [includes/class-link.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-link.php#L128)
```php
\apply_filters( 'activitypub_link_rel', 'nofollow noopener noreferrer' )
```



[← All Hooks](Hooks)
