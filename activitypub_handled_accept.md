
This action is documented in includes/handler/class-accept.php

## Auto-generated Example

```php
/**
 * This action is documented in includes/handler/class-accept.php.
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

- [includes/handler/class-accept.php:99](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-accept.php#L99)
```php
\do_action( 'activitypub_handled_accept', $accept, (array) $user_ids, $success, $result )
```

- [includes/handler/class-accept.php:175](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-accept.php#L175)
```php
\do_action( 'activitypub_handled_accept', $accept, (array) $user_ids, false, $post )
```

- [includes/handler/class-accept.php:186](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-accept.php#L186)
```php
\do_action( 'activitypub_handled_accept', $accept, (array) $user_ids, true, $post )
```



[← All Hooks](Hooks)
