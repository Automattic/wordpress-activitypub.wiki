## Auto-generated Example

```php
/**
 * Callback function for the 'http_request_args' filter.
 *
 * @param array $string_list 
 * @return array The filtered value.
 */
function my_http_request_args_callback( array $string_list ) {
    // Your code here.
    return $string_list;
}
add_filter( 'http_request_args', 'my_http_request_args_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [phpunit/tests/includes/class-test-signature.php:320](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-signature.php#L320)
```php
\apply_filters(
			'http_request_args',
			array(
				'method'      => 'POST',
				'body'        => '{"type":"Create","actor":"https://example.org/author/admin","object":{"type":"Note","content":"Test content."}}',
				'key_id'      => 'https://example.org/author/admin#main-key',
				'private_key' => Actors::get_private_key( 1 ),
				'headers'     => array(
// ...
```

- [phpunit/tests/includes/class-test-signature.php:394](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/includes/class-test-signature.php#L394)
```php
\apply_filters(
			'http_request_args',
			array(
				'method'      => 'POST',
				'body'        => '{"type":"Create","actor":"https://example.org/author/admin","object":{"type":"Note","content":"Test content."}}',
				'headers'     => array(
					'Date' => \gmdate( 'D, d M Y H:i:s T' ),
					'Host' => 'example.org',
				)
// ...
```



[← All Hooks](Hooks)
