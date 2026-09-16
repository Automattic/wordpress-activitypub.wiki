## Auto-generated Example

```php
/**
 * Callback function for the 'wpml_set_element_language_details' action.
 *
 * @param array $string_list 
 */
function my_wpml_set_element_language_details_callback( array $string_list ) {
    // Your code here.
}
add_action( 'wpml_set_element_language_details', 'my_wpml_set_element_language_details_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [integration/class-wpml.php:74](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-wpml.php#L74)
```php
\do_action(
			'wpml_set_element_language_details',
			array(
				'element_id'    => $post_id,
				'element_type'  => 'post_' . \get_post_type( $post_id ),
				'language_code' => $language,
			)
		)
```



[← All Hooks](Hooks)
