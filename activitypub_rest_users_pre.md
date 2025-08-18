# activitypub_rest_users_pre


Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
/**
 * Action triggered prior to the ActivityPub profile being created and sent to the client.
 * @return mixed The filtered value.
 */
function my_activitypub_rest_users_pre_callback() {
    // Your code here.
}
add_filter( 'activitypub_rest_users_pre', 'my_activitypub_rest_users_pre_callback' );
```

## Files

- [includes/rest/class-actors-controller.php:101](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-controller.php#L101)
```php
\do_action( 'activitypub_rest_users_pre' )
```



[← All Hooks](Hooks)
