# activitypub_notification


Action to send ActivityPub notifications.

## Auto-generated Example

```php
/**
 * Action to send ActivityPub notifications.
 *
 * @param Activitypub\Notification $instance 
 */
function my_activitypub_notification_callback( Activitypub\Notification $instance ) {
    // Your code here.
}
add_action( 'activitypub_notification', 'my_activitypub_notification_callback' );
```

## Parameters

- *`Activitypub\Notification`* `$instance` The notification object.

## Files

- [includes/class-notification.php:68](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-notification.php#L68)
```php
do_action( 'activitypub_notification', $this )
```



[← All Hooks](Hooks)
