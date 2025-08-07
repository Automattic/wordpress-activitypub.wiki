
Action to save the response of the remote GET request.

## Auto-generated Example

```php
add_filter(
   'activitypub_safe_remote_get_response',
    function(
        array|WP_Error $response,
        string $url
    ) {
        // Your code here.
        return $response;
    },
    10,
    2
);
```

## Parameters

- *`array|WP_Error`* `$response` The response of the remote GET request.
- *`string`* `$url` The URL endpoint.

## Files

- [includes/class-http.php:114](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L114)
```php
\do_action( 'activitypub_safe_remote_get_response', $response, $url )
```

- [includes/class-http.php:164](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L164)
```php
\do_action( 'activitypub_safe_remote_get_response', $response, $url )
```



[← All Hooks](Hooks)
