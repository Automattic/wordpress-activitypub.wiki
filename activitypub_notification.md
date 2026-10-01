> **DEPRECATED**
> This hook was deprecated in version 7.5.0.


Action to send ActivityPub notifications.

## Auto-generated Example

```php
/**
 * Action to send ActivityPub notifications.
 *
 * @param Activitypub\Notification $instance 
 * @param string                   $7_5_0 
 * @param string                   $activitypub_handled___type_ 
 */
function my_activitypub_notification_callback( Activitypub\Notification $instance, string $7_5_0, string $activitypub_handled___type_ ) {
    // Your code here.
}
add_action( 'activitypub_notification', 'my_activitypub_notification_callback', 10, 3 );
```

## Parameters

- *`Activitypub\Notification`* `$instance` The notification object.
- *`string`* `$7_5_0`
- *`string`* `$activitypub_handled___type_`

## Files

- [includes/class-notification.php:76](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-notification.php#L76)
```php
\do_action_deprecated( 'activitypub_notification', array( $this ), '7.5.0', "activitypub_handled_{$type}" )
```



[← All Hooks](Hooks)
