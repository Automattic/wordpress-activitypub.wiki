## Auto-generated Example

```php
/**
 * Callback function for the 'litespeed_control_set_nocache' action.
 *
 * @param string $activitypub__accept_order_and_quality_disagree 
 */
function my_litespeed_control_set_nocache_callback( string $activitypub__accept_order_and_quality_disagree ) {
    // Your code here.
}
add_action( 'litespeed_control_set_nocache', 'my_litespeed_control_set_nocache_callback' );
```

## Parameters

- *`string`* `$activitypub__accept_order_and_quality_disagree`

## Files

- [integration/class-litespeed-cache.php:99](https://github.com/Automattic/wordpress-activitypub/blob/trunk/integration/class-litespeed-cache.php#L99)
```php
\do_action( 'litespeed_control_set_nocache', 'ActivityPub: Accept order and quality disagree' )
```



[← All Hooks](Hooks)
