## Auto-generated Example

```php
/**
 * Callback function for the 'wpml_active_languages' filter.
 *
 * @param mixed $ret 
 * @return mixed The filtered value.
 */
function my_wpml_active_languages_callback( $ret ) {
    // Your code here.
    return $ret;
}
add_filter( 'wpml_active_languages', 'my_wpml_active_languages_callback' );
```

## Parameters

- `$ret`

## Files

- [integration/class-wpml.php:70](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-wpml.php#L70)
```php
\apply_filters( 'wpml_active_languages', null )
```



[← All Hooks](Hooks)
