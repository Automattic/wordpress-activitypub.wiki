
Fires before an HTTP POST request is made.

## Auto-generated Example

```php
add_filter(
   'activitypub_pre_http_post',
    'my_activitypub_pre_http_post_callback',
    10,
    3
);

function my_activitypub_pre_http_post_callback(
    string $url,
    string $body,
    int $user_id
) {
    // Your code here.
    return $url;
}
```

## Parameters

- *`string`* `$url` The URL endpoint.
- *`string`* `$body` The POST body.
- *`int`* `$user_id` The WordPress User ID.

## Files

- [includes/class-http.php:36](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L36)
```php
\do_action( 'activitypub_pre_http_post', $url, $body, $user_id )
```



[← All Hooks](Hooks)
