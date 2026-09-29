
Filters the redirect URL.

This filter runs after the type-specific filters and allows for final modifications
to the interaction URL regardless of the object type.

## Auto-generated Example

```php
/**
 * Filters the redirect URL.
 * 
 * This filter runs after the type-specific filters and allows for final modifications
 * to the interaction URL regardless of the object type.
 *
 * @param string $redirect_url 
 * @param string $uri 
 * @param array  $object 
 * @param string $intent 
 * @return string The filtered value.
 */
function my_activitypub_interactions_url_callback( string $redirect_url, string $uri, array $object, string $intent ) {
    // Your code here.
    return $redirect_url;
}
add_filter( 'activitypub_interactions_url', 'my_activitypub_interactions_url_callback', 10, 4 );
```

## Parameters

- *`string`* `$redirect_url` The URL to redirect to.
- *`string`* `$uri` The URI of the object.
- *`array`* `$object` The object being interacted with.
- *`string`* `$intent` The intent of the interaction.

## Files

- [includes/rest/class-interaction-controller.php:226](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-interaction-controller.php#L226)
```php
\apply_filters( 'activitypub_interactions_url', $redirect_url, $uri, $object, $intent )
```



[← All Hooks](Hooks)
