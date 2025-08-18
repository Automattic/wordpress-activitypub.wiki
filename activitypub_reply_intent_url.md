# activitypub_reply_intent_url


Filters the reply intent URL.

## Auto-generated Example

```php
/**
 * Filters the reply intent URL.
 *
 * @param string $url 
 * @return string The filtered value.
 */
function my_activitypub_reply_intent_url_callback( string $url ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_reply_intent_url', 'my_activitypub_reply_intent_url_callback' );
```

## Parameters

- *`string`* `$url` The reply intent URL.

## Files

- [includes/functions.php:1106](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1106)
```php
\apply_filters( 'activitypub_reply_intent_url', $url )
```



[← All Hooks](Hooks)
