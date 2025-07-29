
Filters the preemptive return value of a remote object request.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_http_get_remote_object',
    'my_activitypub_pre_http_get_remote_object_callback',
    10,
    2
);

function my_activitypub_pre_http_get_remote_object_callback(
    array|string $response = null,
    array|string $url_or_object = null
) {
    // Your code here.
    return null;
}
```

## Parameters

- *`array|string|null`* `$response` The response.
- *`array|string|null`* `$url_or_object` The Object or the Object URL.

## Files

- [includes/class-http.php:234](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L234)
```php
apply_filters( 'activitypub_pre_http_get_remote_object', null, $url_or_object )
```



[← All Hooks](Hooks)
