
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

- [phpunit/tests/integration/class-test-nodeinfo.php:388](https://github.com/Automattic/wordpress-activitypub/blob/trunk/phpunit/tests/integration/class-test-nodeinfo.php#L388)
```php
apply_filters( 'nodeinfo_data', array( 'protocols' => array() ), '2.0' )
```

- [includes/rest/class-nodeinfo-controller.php:177](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-nodeinfo-controller.php#L177)
```php
\apply_filters( 'nodeinfo_data', $nodeinfo, $version )
```



[← All Hooks](Hooks)
