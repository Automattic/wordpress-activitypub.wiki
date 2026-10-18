
Filters the quote intent URL.

## Auto-generated Example

```php
/**
 * Filters the quote intent URL.
 *
 * @param string $url 
 * @return string The filtered value.
 */
function my_activitypub_quote_intent_url_callback( string $url ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_quote_intent_url', 'my_activitypub_quote_intent_url_callback' );
```

## Parameters

- *`string`* `$url` The quote intent URL.

## Files

- [includes/functions-post.php:559](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-post.php#L559)
```php
\apply_filters( 'activitypub_quote_intent_url', $url )
```



[← All Hooks](Hooks)
