
This action is documented in includes/handler/class-reject.php

## Auto-generated Example

```php
/**
 * This action is documented in includes/handler/class-reject.php.
 *
 * @param array             $reject 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param WP_Post|\WP_Error $result 
 */
function my_activitypub_handled_reject_callback( array $reject, Activitypub\int[] $user_ids, bool $success, WP_Post|\WP_Error $result ) {
    // Your code here.
}
add_action( 'activitypub_handled_reject', 'my_activitypub_handled_reject_callback', 10, 4 );
```

## Parameters

- *`array`* `$reject` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`WP_Post|\WP_Error`* `$result` Actor post on success, WP_Error on failure.

## Files

- [includes/handler/class-reject.php:99](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-reject.php#L99)
```php
\do_action( 'activitypub_handled_reject', $reject, (array) $user_ids, $success, $result )
```

- [includes/handler/class-reject.php:145](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-reject.php#L145)
```php
\do_action( 'activitypub_handled_reject', $reject, (array) $user_ids, true, $post )
```



[← All Hooks](Hooks)
