
Filter the global attributes to remove from all elements.

## Auto-generated Example

```php
/**
 * Filter the global attributes to remove from all elements.
 *
 * @param array $remove_attrs 
 * @return array The filtered value.
 */
function my_activitypub_remove_html_attributes_callback( array $remove_attrs ) {
    // Your code here.
    return $remove_attrs;
}
add_filter( 'activitypub_remove_html_attributes', 'my_activitypub_remove_html_attributes_callback' );
```

## Parameters

- *`array`* `$remove_attrs` Global attributes to remove.

## Files

- [includes/class-sanitize.php:302](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-sanitize.php#L302)
```php
\apply_filters( 'activitypub_remove_html_attributes', $remove_attrs )
```



[← All Hooks](Hooks)
