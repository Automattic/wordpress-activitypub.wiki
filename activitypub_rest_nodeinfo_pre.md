# activitypub_rest_nodeinfo_pre


Fires before the NodeInfo data is created and sent to the client.

## Auto-generated Example

```php
/**
 * Fires before the NodeInfo data is created and sent to the client.
 *
 * @param string $version 
 * @return string The filtered value.
 */
function my_activitypub_rest_nodeinfo_pre_callback( string $version ) {
    // Your code here.
    return $version;
}
add_filter( 'activitypub_rest_nodeinfo_pre', 'my_activitypub_rest_nodeinfo_pre_callback' );
```

## Parameters

- *`string`* `$version` The NodeInfo version.

## Files

- [includes/rest/class-nodeinfo-controller.php:120](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-nodeinfo-controller.php#L120)
```php
\do_action( 'activitypub_rest_nodeinfo_pre', $version )
```



[← All Hooks](Hooks)
