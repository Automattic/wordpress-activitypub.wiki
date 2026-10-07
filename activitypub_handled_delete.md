
Fires after an ActivityPub Delete activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Delete activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param mixed             $result 
 */
function my_activitypub_handled_delete_callback( array $activity, Activitypub\int[] $user_ids, bool $success, mixed $result = null ) {
    // Your code here.
}
add_action( 'activitypub_handled_delete', 'my_activitypub_handled_delete_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`mixed|null`* `$result` The result of the delete operation.

## Files

- [includes/handler/class-delete.php:183](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-delete.php#L183)
```php
\do_action( 'activitypub_handled_delete', $activity, (array) $user_ids, true, $post )
```

- [includes/handler/class-delete.php:213](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-delete.php#L213)
```php
\do_action( 'activitypub_handled_delete', $activity, (array) $user_ids, $success, $result )
```

- [includes/handler/class-delete.php:236](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-delete.php#L236)
```php
\do_action( 'activitypub_handled_delete', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
