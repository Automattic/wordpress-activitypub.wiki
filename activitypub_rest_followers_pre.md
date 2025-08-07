
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_followers_pre',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-followers-controller.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-followers-controller.php#L91)
```php
\do_action( 'activitypub_rest_followers_pre' )
```



[← All Hooks](Hooks)
