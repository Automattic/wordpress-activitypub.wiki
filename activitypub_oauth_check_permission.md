
Filter to override OAuth permission check.

Useful for testing. Return true to bypass OAuth check, false to continue.

## Auto-generated Example

```php
/**
 * Filter to override OAuth permission check.
 * 
 * Useful for testing. Return true to bypass OAuth check, false to continue.
 *
 * @param bool            $result 
 * @param WP_REST_Request $request 
 * @param string          $scope 
 * @return bool The filtered value.
 */
function my_activitypub_oauth_check_permission_callback( bool $result = null, WP_REST_Request $request, string $scope = null ) {
    // Your code here.
    return null;
}
add_filter( 'activitypub_oauth_check_permission', 'my_activitypub_oauth_check_permission_callback', 10, 3 );
```

## Parameters

- *`bool|null`* `$result` The permission result. Null to continue normal check.
- *`WP_REST_Request`* `$request` The REST request.
- *`string|null`* `$scope` Required scope.

## Files

- [includes/oauth/class-server.php:307](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/oauth/class-server.php#L307)
```php
\apply_filters( 'activitypub_oauth_check_permission', null, $request, $scope )
```



[← All Hooks](Hooks)
