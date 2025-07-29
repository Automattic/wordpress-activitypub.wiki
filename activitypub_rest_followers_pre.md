
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_followers_pre',
    'my_activitypub_rest_followers_pre_callback'
);

function my_activitypub_rest_followers_pre_callback() {
    // Your code here.
}
```

## Files

- [includes/rest/class-followers-controller.php:96](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-followers-controller.php#L96)
```php
\do_action( 'activitypub_rest_followers_pre' )
```



[← All Hooks](Hooks)
