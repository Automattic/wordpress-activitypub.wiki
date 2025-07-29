
Filters the reply intent URL.

## Auto-generated Example

```php
add_filter(
   'activitypub_reply_intent_url',
    'my_activitypub_reply_intent_url_callback'
);

function my_activitypub_reply_intent_url_callback( string $url ) {
    // Your code here.
    return $url;
}
```

## Parameters

- *`string`* `$url` The reply intent URL.

## Files

- [includes/functions.php:1102](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1102)
```php
\apply_filters( 'activitypub_reply_intent_url', $url )
```



[← All Hooks](Hooks)
