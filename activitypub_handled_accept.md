
Fires after an ActivityPub Accept activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub Accept activity has been handled.
 *
 * @param array             $accept 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param WP_Post|\WP_Error $result 
 */
function my_activitypub_handled_accept_callback( array $accept, Activitypub\int[] $user_ids, bool $success, WP_Post|\WP_Error $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_accept', 'my_activitypub_handled_accept_callback', 10, 4 );
```

## Parameters

- *`array`* `$accept` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Post|\WP_Error`* `$result` The remote actor post or error.

## Files

- [includes/handler/class-accept.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-accept.php#L73)
```php
\do_action( 'activitypub_handled_accept', $accept, (array) $user_ids, $success, $result )
```



[← All Hooks](Hooks)
