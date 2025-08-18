# activitypub_rest_followers_pre


Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered prior to the ActivityPub profile being created and sent to the client.
 * @return mixed The filtered value.
 */
function my_activitypub_rest_followers_pre_callback() {
    // Your code here.
}
add_filter( 'activitypub_rest_followers_pre', 'my_activitypub_rest_followers_pre_callback' );
```

## Files

- [includes/rest/class-followers-controller.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-followers-controller.php#L91)
```php
\do_action( 'activitypub_rest_followers_pre' )
```



[← All Hooks](Hooks)
