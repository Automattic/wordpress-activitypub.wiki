# activitypub_reply_intent_params


Filters the reply intent parameters.

## Auto-generated Example

```php
/**
 * Filters the reply intent parameters.
 *
 * @param array $params 
 * @return array The filtered value.
 */
function my_activitypub_reply_intent_params_callback( array $params ) {
    // Your code here.
    return $params;
}
add_filter( 'activitypub_reply_intent_params', 'my_activitypub_reply_intent_params_callback' );
```

## Parameters

- *`array`* `$params` The reply intent parameters.

## Files

- [includes/functions.php:1094](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1094)
```php
\apply_filters( 'activitypub_reply_intent_params', array() )
```



[← All Hooks](Hooks)
