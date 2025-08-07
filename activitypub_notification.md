
Action to send ActivityPub notifications.

## Auto-generated Example

```php
add_action(
   'activitypub_notification',
    function( Activitypub\Notification $instance ) {
        // Your code here.
    }
);
```

## Parameters

- *`Activitypub\Notification`* `$instance` The notification object.

## Files

- [includes/class-notification.php:68](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-notification.php#L68)
```php
do_action( 'activitypub_notification', $this )
```



[← All Hooks](Hooks)
