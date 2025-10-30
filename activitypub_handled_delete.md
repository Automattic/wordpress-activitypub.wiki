
Fires after an ActivityPub Delete activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Delete activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param Activitypub\mixed $result 
 * @return array The filtered value.
 */
function my_activitypub_handled_delete_callback( array $activity, Activitypub\int[] $user_ids, bool $success, Activitypub\mixed $result = null ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_delete', 'my_activitypub_handled_delete_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`Activitypub\mixed|null`* `$result` The result of the delete operation.

## Files

- [includes/handler/class-delete.php:124](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-delete.php#L124)
```php
\do_action( 'activitypub_handled_delete', $activity, (array) $user_ids, $success, $result )
```

- [includes/handler/class-delete.php:145](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-delete.php#L145)
```php
\do_action( 'activitypub_handled_delete', $activity, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
