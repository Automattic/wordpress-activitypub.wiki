
Fires before the ActivityPub inbox is created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_inbox_pre',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-actors-inbox-controller.php:121](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L121)
```php
\do_action( 'activitypub_rest_inbox_pre' )
```



[← All Hooks](Hooks)
