
Filter the final allowed HTML for ActivityPub content.

## Auto-generated Example

```php
/**
 * Filter the final allowed HTML for ActivityPub content.
 *
 * @param array $allowed_html 
 * @return array The filtered value.
 */
function my_activitypub_allowed_html_callback( array $allowed_html ) {
    // Your code here.
    return $allowed_html;
}
add_filter( 'activitypub_allowed_html', 'my_activitypub_allowed_html_callback' );
```

## Parameters

- *`array`* `$allowed_html` The allowed HTML structure for wp_kses.

## Files

- [includes/class-sanitize.php:289](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-sanitize.php#L289)
```php
\apply_filters( 'activitypub_allowed_html', $allowed_html )
```



[← All Hooks](Hooks)
