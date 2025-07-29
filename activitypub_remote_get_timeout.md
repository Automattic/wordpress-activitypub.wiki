
Filters the timeout duration for remote GET requests in ActivityPub.

## Auto-generated Example

```php
add_filter(
   'activitypub_remote_get_timeout',
    'my_activitypub_remote_get_timeout_callback'
);

function my_activitypub_remote_get_timeout_callback( int $timeout ) {
    // Your code here.
    return $timeout;
}
```

## Parameters

- *`int`* `$timeout` The timeout value in seconds. Default 100 seconds.

## Files

- [includes/class-http.php:135](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-http.php#L135)
```php
\apply_filters( 'activitypub_remote_get_timeout', 100 )
```



[← All Hooks](Hooks)
