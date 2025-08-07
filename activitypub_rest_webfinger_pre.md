
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_webfinger_pre',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-webfinger-controller.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-webfinger-controller.php#L69)
```php
\do_action( 'activitypub_rest_webfinger_pre' )
```



[← All Hooks](Hooks)
