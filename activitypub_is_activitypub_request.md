# activitypub_is_activitypub_request


Filters whether the current request is an ActivityPub request.

## Auto-generated Example

```php
/**
 * Filters whether the current request is an ActivityPub request.
 *
 * @param bool $is_activitypub_request 
 * @return bool The filtered value.
 */
function my_activitypub_is_activitypub_request_callback( bool $is_activitypub_request ) {
    // Your code here.
    return $is_activitypub_request;
}
add_filter( 'activitypub_is_activitypub_request', 'my_activitypub_is_activitypub_request_callback' );
```

## Parameters

- *`bool`* `$is_activitypub_request` True if the request is an ActivityPub request, false otherwise.

## Files

- [includes/class-query.php:304](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-query.php#L304)
```php
\apply_filters( 'activitypub_is_activitypub_request', $this->is_activitypub_request )
```



[← All Hooks](Hooks)
