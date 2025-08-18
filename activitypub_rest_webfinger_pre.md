# activitypub_rest_webfinger_pre


Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered prior to the ActivityPub profile being created and sent to the client.
 * @return mixed The filtered value.
 */
function my_activitypub_rest_webfinger_pre_callback() {
    // Your code here.
}
add_filter( 'activitypub_rest_webfinger_pre', 'my_activitypub_rest_webfinger_pre_callback' );
```

## Files

- [includes/rest/class-webfinger-controller.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-webfinger-controller.php#L69)
```php
\do_action( 'activitypub_rest_webfinger_pre' )
```



[← All Hooks](Hooks)
