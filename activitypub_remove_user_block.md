
Fired when an actor is unblocked.

## Auto-generated Example

```php
/**
 * Fired when an actor is unblocked.
 *
 * @param string $actor_id 
 * @param string $type 
 * @param int    $user_id 
 */
function my_activitypub_remove_user_block_callback( string $actor_id, string $type, int $user_id ) {
    // Your code here.
}
add_action( 'activitypub_remove_user_block', 'my_activitypub_remove_user_block_callback', 10, 3 );
```

## Parameters

- *`string`* `$actor_id` The ActivityPub ID of the unblocked actor.
- *`string`* `$type` The block type (actor, domain, keyword).
- *`int`* `$user_id` The user ID.

## Files

- [includes/class-moderation.php:291](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-moderation.php#L291)
```php
\do_action( 'activitypub_remove_user_block', $value, $type, $user_id )
```

- [includes/collection/class-blocked-actors.php:79](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-blocked-actors.php#L79)
```php
\do_action( 'activitypub_remove_user_block', unescape_guid( $actor_post->guid ), Moderation::TYPE_ACTOR, $user_id )
```



[← All Hooks](Hooks)
