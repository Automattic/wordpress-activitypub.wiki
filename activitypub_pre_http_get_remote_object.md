
Filters the preemptive return value of a remote object request.

## Auto-generated Example

```php
add_filter(
    'activitypub_pre_http_get_remote_object',
    function (
        array|string $response = null,
        array|string $url_or_object = null
    ) {
        // Your code here
        return $response;
    },
    10,
    2
);
```

## Parameters

- *`array|string|null`* `$response` The response.
- *`array|string|null`* `$url_or_object` The Object or the Object URL.

## Files

- [includes/class-http.php:240](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L240)
```php
apply_filters( 'activitypub_pre_http_get_remote_object', null, $url_or_object )
```



[Hooks](Hooks)
