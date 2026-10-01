
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered prior to the ActivityPub profile being created and sent to the client.
 */
function my_activitypub_rest_webfinger_pre_callback() {
    // Your code here.
}
add_action( 'activitypub_rest_webfinger_pre', 'my_activitypub_rest_webfinger_pre_callback' );
```

## Files

- [includes/rest/class-webfinger-controller.php:71](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-webfinger-controller.php#L71)
```php
\do_action( 'activitypub_rest_webfinger_pre' )
```



[← All Hooks](Hooks)
