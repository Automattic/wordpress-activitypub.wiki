# activitypub_defer_signature_verification


Filter to defer signature verification.

Skip signature verification for debugging purposes or to reduce load for
certain Activity-Types, like "Delete".

## Auto-generated Example

```php
/**
 * Filter to defer signature verification.
 * 
 * Skip signature verification for debugging purposes or to reduce load for
 * certain Activity-Types, like "Delete".
 *
 * @param bool            $defer 
 * @param WP_REST_Request $request 
 * @return bool Whether to defer signature verification.
 */
function my_activitypub_defer_signature_verification_callback( bool $defer, WP_REST_Request $request ) {
    // Your code here.
    return $defer;
}
add_filter( 'activitypub_defer_signature_verification', 'my_activitypub_defer_signature_verification_callback', 10, 2 );
```

## Parameters

- *`bool`* `$defer` Whether to defer signature verification.
- *`WP_REST_Request`* `$request` The request used to generate the response.

## Returns

`bool` Whether to defer signature verification.

## Files

- [includes/rest/class-server.php:71](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-server.php#L71)
```php
\apply_filters( 'activitypub_defer_signature_verification', false, $request )
```



[← All Hooks](Hooks)
