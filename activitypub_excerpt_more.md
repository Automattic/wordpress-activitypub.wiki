# activitypub_excerpt_more


Filters the excerpt more value.

## Auto-generated Example

```php
/**
 * Filters the excerpt more value.
 *
 * @param string $excerpt_more 
 * @return string The filtered value.
 */
function my_activitypub_excerpt_more_callback( string $excerpt_more ) {
    // Your code here.
    return $excerpt_more;
}
add_filter( 'activitypub_excerpt_more', 'my_activitypub_excerpt_more_callback' );
```

## Parameters

- *`string`* `$excerpt_more` The excerpt more.

## Files

- [includes/functions.php:1205](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1205)
```php
\apply_filters( 'activitypub_excerpt_more', '[…]' )
```



[← All Hooks](Hooks)
