
Filters the quote intent parameters.

## Auto-generated Example

```php
/**
 * Filters the quote intent parameters.
 *
 * @param array $params 
 * @return array The filtered value.
 */
function my_activitypub_quote_intent_params_callback( array $params ) {
    // Your code here.
    return $params;
}
add_filter( 'activitypub_quote_intent_params', 'my_activitypub_quote_intent_params_callback' );
```

## Parameters

- *`array`* `$params` The quote intent parameters.

## Files

- [includes/functions-post.php:603](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-post.php#L603)
```php
\apply_filters( 'activitypub_quote_intent_params', array() )
```



[← All Hooks](Hooks)
