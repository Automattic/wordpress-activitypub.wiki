## Auto-generated Example

```php
/**
 * Callback function for the 'litespeed_control_set_nocache' action.
 *
 * @param string $activitypub__cache_bucket_and_request_disagree 
 */
function my_litespeed_control_set_nocache_callback( string $activitypub__cache_bucket_and_request_disagree ) {
    // Your code here.
}
add_action( 'litespeed_control_set_nocache', 'my_litespeed_control_set_nocache_callback' );
```

## Parameters

- *`string`* `$activitypub__cache_bucket_and_request_disagree`

## Files

- [integration/class-litespeed-cache.php:104](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-litespeed-cache.php#L104)
```php
\do_action( 'litespeed_control_set_nocache', 'ActivityPub: cache bucket and request disagree' )
```



[← All Hooks](Hooks)
