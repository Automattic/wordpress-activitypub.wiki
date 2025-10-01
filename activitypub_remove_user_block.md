
Fired when a domain or keyword is unblocked.

## Auto-generated Example

```php
/**
 * Fired when a domain or keyword is unblocked.
 *
 * @param string $value 
 * @param string $type 
 * @param int    $user_id 
 * @return string The filtered value.
 */
function my_activitypub_remove_user_block_callback( string $value, string $type, int $user_id ) {
    // Your code here.
    return $value;
}
add_filter( 'activitypub_remove_user_block', 'my_activitypub_remove_user_block_callback', 10, 3 );
```

## Parameters

- *`string`* `$value` The unblocked domain or keyword.
- *`string`* `$type` The block type (actor, domain, keyword).
- *`int`* `$user_id` The user ID.

## Files

- [includes/collection/class-blocked-actors.php:78](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-blocked-actors.php#L78)
```php
\do_action( 'activitypub_remove_user_block', $value, Moderation::TYPE_ACTOR, $user_id )
```

- [includes/class-moderation.php:166](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-moderation.php#L166)
```php
\do_action( 'activitypub_remove_user_block', $value, $type, $user_id )
```



[← All Hooks](Hooks)
