
Filters the ActivityPub inbox data before it is sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_inbox_array',
    'my_activitypub_rest_inbox_array_callback'
);

function my_activitypub_rest_inbox_array_callback( array $response ) {
    // Your code here.
    return $response;
}
```

## Parameters

- *`array`* `$response` The ActivityPub inbox array.

## Files

- [includes/rest/class-actors-inbox-controller.php:141](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L141)
```php
\apply_filters( 'activitypub_rest_inbox_array', $response )
```



[← All Hooks](Hooks)
