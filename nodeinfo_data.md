
Filter the NodeInfo data.

## Auto-generated Example

```php
/**
 * Filter the NodeInfo data.
 *
 * @param array  $nodeinfo 
 * @param string $version 
 * @return array The filtered value.
 */
function my_nodeinfo_data_callback( array $nodeinfo, string $version ) {
    // Your code here.
    return $nodeinfo;
}
add_filter( 'nodeinfo_data', 'my_nodeinfo_data_callback', 10, 2 );
```

## Parameters

- *`array`* `$nodeinfo` The NodeInfo data.
- *`string`* `$version` The NodeInfo version.

## Files

- [includes/rest/class-nodeinfo-controller.php:177](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-nodeinfo-controller.php#L177)
```php
\apply_filters( 'nodeinfo_data', $nodeinfo, $version )
```



[← All Hooks](Hooks)
