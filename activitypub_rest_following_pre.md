
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_following_pre',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-following-controller.php:97](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-following-controller.php#L97)
```php
\do_action( 'activitypub_rest_following_pre' )
```



[← All Hooks](Hooks)
