# activitypub_inbox_


ActivityPub inbox action for specific activity types.

## Auto-generated Example

```php
/**
 * ActivityPub inbox action for specific activity types.
 *
 * @param array                          $data 
 * @param int                            $user_id 
 * @param Activitypub\Activity|\WP_Error $activity 
 * @return array The filtered value.
 */
function my_activitypub_inbox__callback( array $data, int $user_id, Activitypub\Activity|\WP_Error $activity ) {
    // Your code here.
    return $data;
}
add_filter( 'activitypub_inbox_', 'my_activitypub_inbox__callback', 10, 3 );
```

## Parameters

- *`array`* `$data` The data array.
- *`int`* `$user_id` The user ID.
- *`Activitypub\Activity|\WP_Error`* `$activity` The Activity object.

## Files

- [includes/rest/class-actors-inbox-controller.php:199](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L199)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity )
```

- [includes/rest/class-inbox-controller.php:201](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L201)
```php
\do_action( 'activitypub_inbox_' . $type, $data, $user_id, $activity )
```



[← All Hooks](Hooks)
