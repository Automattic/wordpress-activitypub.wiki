
Filter whether PKCE is required for public OAuth clients.

Return true to enforce PKCE (recommended per OAuth 2.1).
Default false for backward compatibility with older clients.

## Auto-generated Example

```php
/**
 * Filter whether PKCE is required for public OAuth clients.
 * 
 * Return true to enforce PKCE (recommended per OAuth 2.1).
 * Default false for backward compatibility with older clients.
 *
 * @param bool   $require 
 * @param string $client_id 
 * @return bool The filtered value.
 */
function my_activitypub_oauth_require_pkce_callback( bool $require, string $client_id ) {
    // Your code here.
    return $require;
}
add_filter( 'activitypub_oauth_require_pkce', 'my_activitypub_oauth_require_pkce_callback', 10, 2 );
```

## Parameters

- *`bool`* `$require` Whether to require PKCE. Default false.
- *`string`* `$client_id` The OAuth client ID.

## Files

- [includes/oauth/class-authorization-code.php:83](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/oauth/class-authorization-code.php#L83)
```php
\apply_filters( 'activitypub_oauth_require_pkce', false, $client_id )
```



[← All Hooks](Hooks)
