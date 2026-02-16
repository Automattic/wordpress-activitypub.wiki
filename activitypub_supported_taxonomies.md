
Filters the taxonomies supported for term redirects.

## Auto-generated Example

```php
/**
 * Filters the taxonomies supported for term redirects.
 *
 * @param array $supported_taxonomies_array_of_taxonomy_names_default 
 * @return array The filtered value.
 */
function my_activitypub_supported_taxonomies_callback( array $supported_taxonomies_array_of_taxonomy_names_default ) {
    // Your code here.
    return $supported_taxonomies_array_of_taxonomy_names_default;
}
add_filter( 'activitypub_supported_taxonomies', 'my_activitypub_supported_taxonomies_callback' );
```

## Parameters

- *`array`* `$supported_taxonomies_array_of_taxonomy_names_default` Other variable names: `$string_list`

## Files

- [includes/class-router.php:293](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-router.php#L293)
```php
\apply_filters( 'activitypub_supported_taxonomies', array( 'category', 'post_tag' ) )
```



[← All Hooks](Hooks)
