
Filters the reply intent parameters.

## Auto-generated Example

```php
add_filter(
   'activitypub_reply_intent_params',
    function( array $params ) {
        // Your code here.
        return $params;
    }
);
```

## Parameters

- *`array`* `$params` The reply intent parameters.

## Files

- [includes/functions.php:1094](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1094)
```php
\apply_filters( 'activitypub_reply_intent_params', array() )
```



[← All Hooks](Hooks)
