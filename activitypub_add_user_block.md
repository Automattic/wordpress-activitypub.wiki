
Fired when an actor is blocked.

## Auto-generated Example

```php
/**
 * Fired when an actor is blocked.
 *
 * @param string $value 
 * @param string $type 
 * @param int    $user_id 
 */
function my_activitypub_add_user_block_callback( string $value, string $type, int $user_id ) {
    // Your code here.
}
add_action( 'activitypub_add_user_block', 'my_activitypub_add_user_block_callback', 10, 3 );
```

## Parameters

- *`string`* `$value` The blocked domain or keyword.
- *`string`* `$type` The block type (actor, domain, keyword).
- *`int`* `$user_id` The user ID.

## Files

- [includes/class-moderation.php:254](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-moderation.php#L254)
```php
\do_action( 'activitypub_add_user_block', $value, $type, $user_id )
```

- [includes/collection/class-blocked-actors.php:42](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-blocked-actors.php#L42)
```php
\do_action( 'activitypub_add_user_block', unescape_guid( $actor_post->guid ), Moderation::TYPE_ACTOR, $user_id )
```



[← All Hooks](Hooks)
