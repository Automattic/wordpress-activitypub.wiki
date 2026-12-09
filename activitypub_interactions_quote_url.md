
Filters the URL used for quoting an ActivityPub object.

## Auto-generated Example

```php
/**
 * Filters the URL used for quoting an ActivityPub object.
 *
 * @param string $redirect_url 
 * @param string $uri 
 * @param array  $object 
 * @param string $intent 
 * @return string The filtered value.
 */
function my_activitypub_interactions_quote_url_callback( string $redirect_url, string $uri, array $object, string $intent ) {
    // Your code here.
    return $redirect_url;
}
add_filter( 'activitypub_interactions_quote_url', 'my_activitypub_interactions_quote_url_callback', 10, 4 );
```

## Parameters

- *`string`* `$redirect_url` The URL to redirect to.
- *`string`* `$uri` The URI of the object to quote.
- *`array`* `$object` The full object data being quoted.
- *`string`* `$intent` The intent of the interaction.

## Files

- [includes/rest/class-interaction-controller.php:272](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-interaction-controller.php#L272)
```php
\apply_filters( 'activitypub_interactions_quote_url', $redirect_url, $uri, $object, $intent )
```



[← All Hooks](Hooks)
