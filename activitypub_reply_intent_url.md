
Filters the reply intent URL.

## Auto-generated Example

```php
add_filter(
    'activitypub_reply_intent_url',
    function ( string $url ) {
        // Your code here
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` The reply intent URL.

## Files

- [includes/functions.php:1104](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1104)
```php
\apply_filters( 'activitypub_reply_intent_url', $url )
```



[Hooks](Hooks)
