
Action triggered when adding an object to the outbox fails.

## Auto-generated Example

```php
/**
 * Action triggered when adding an object to the outbox fails.
 *
 * @param WP_Error $activity 
 * @param mixed    $data 
 * @param string   $activity_type 
 * @param int      $user_id 
 * @param string   $content_visibility 
 */
function my_activitypub_add_to_outbox_failed_callback( WP_Error $activity, mixed $data, string $activity_type = null, int $user_id, string $content_visibility ) {
    // Your code here.
}
add_action( 'activitypub_add_to_outbox_failed', 'my_activitypub_add_to_outbox_failed_callback', 10, 5 );
```

## Parameters

- *`WP_Error`* `$activity` The error object or false.
- *`mixed`* `$data` The object that failed to be added to the outbox.
- *`string|null`* `$activity_type` The type of the Activity or null if `$data` is an Activity.
- *`int`* `$user_id` The User ID.
- *`string`* `$content_visibility` The visibility of the content. See `constants.php` for possible values: `ACTIVITYPUB_CONTENT_VISIBILITY_*`.

## Files

- [includes/functions-federation.php:179](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-federation.php#L179)
```php
\do_action( 'activitypub_add_to_outbox_failed', $activity, $data, $activity_type, $user_id, $content_visibility )
```

- [includes/functions-federation.php:196](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-federation.php#L196)
```php
\do_action( 'activitypub_add_to_outbox_failed', $outbox_activity_id, $data, $activity_type, $user_id, $content_visibility )
```



[← All Hooks](Hooks)
