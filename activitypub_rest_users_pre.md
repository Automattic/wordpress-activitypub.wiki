
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_users_pre',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-actors-controller.php:101](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-controller.php#L101)
```php
\do_action( 'activitypub_rest_users_pre' )
```



[← All Hooks](Hooks)
