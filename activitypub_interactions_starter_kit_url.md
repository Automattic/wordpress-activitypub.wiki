# activitypub_interactions_starter_kit_url


Filters the URL used for importing a Starter Kit collection.

## Auto-generated Example

```php
/**
 * Filters the URL used for importing a Starter Kit collection.
 *
 * @param string $redirect_url 
 * @param string $uri 
 * @param array  $object 
 * @return string The filtered value.
 */
function my_activitypub_interactions_starter_kit_url_callback( string $redirect_url, string $uri, array $object ) {
    // Your code here.
    return $redirect_url;
}
add_filter( 'activitypub_interactions_starter_kit_url', 'my_activitypub_interactions_starter_kit_url_callback', 10, 3 );
```

## Parameters

- *`string`* `$redirect_url` The URL to redirect to.
- *`string`* `$uri` The URI of the collection to import.
- *`array`* `$object` The full collection object data.

## Files

- [includes/rest/class-interaction-controller.php:150](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-interaction-controller.php#L150)
```php
\apply_filters( 'activitypub_interactions_starter_kit_url', $redirect_url, $uri, $object )
```



[← All Hooks](Hooks)
