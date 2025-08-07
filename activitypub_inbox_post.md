
Fires after the ActivityPub inbox has been created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_inbox_post',
    function() {
        // Your code here.
    }
);
```

## Files

- [includes/rest/class-actors-inbox-controller.php:147](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L147)
```php
\do_action( 'activitypub_inbox_post' )
```



[← All Hooks](Hooks)
