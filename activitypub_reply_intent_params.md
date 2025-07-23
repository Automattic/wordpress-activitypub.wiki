
Filters the reply intent parameters.

## Auto-generated Example

```php
add_filter(
    'activitypub_reply_intent_params',
    function ( array $params ) {
        // Your code here
        return $params;
    }
);
```

## Parameters

- *`array`* `$params` The reply intent parameters.

## Files

- [includes/functions.php:1092](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1092)
```php
\apply_filters( 'activitypub_reply_intent_params', array() )
```



[Hooks](Hooks)
