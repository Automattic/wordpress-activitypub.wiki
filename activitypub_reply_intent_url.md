
Filters the reply intent URL.

## Auto-generated Example

```php
add_filter(
   'activitypub_reply_intent_url',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` The reply intent URL.

## Files

- [includes/functions.php:1106](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1106)
```php
\apply_filters( 'activitypub_reply_intent_url', $url )
```



[← All Hooks](Hooks)
