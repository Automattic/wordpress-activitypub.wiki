
Filters the error codes that qualify for a retry.

## Auto-generated Example

```php
/**
 * Filters the error codes that qualify for a retry.
 *
 * @param Activitypub\int[] $retry_error_codes 
 * @return Activitypub\int[] The filtered value.
 */
function my_activitypub_dispatcher_retry_error_codes_callback( Activitypub\int[] $retry_error_codes ) {
    // Your code here.
    return $retry_error_codes;
}
add_filter( 'activitypub_dispatcher_retry_error_codes', 'my_activitypub_dispatcher_retry_error_codes_callback' );
```

## Parameters

- *`Activitypub\int[]`* `$retry_error_codes` The error codes. Default array( 408, 429, 500, 502, 503, 504 ).

## Files

- [includes/class-dispatcher.php:107](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-dispatcher.php#L107)
```php
apply_filters( 'activitypub_dispatcher_retry_error_codes', array( 408, 429, 500, 502, 503, 504 ) )
```



[← All Hooks](Hooks)
