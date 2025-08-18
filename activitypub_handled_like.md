# activitypub_handled_like


Fires after a Like has been handled.

## Auto-generated Example

```php
/**
 * Fires after a Like has been handled.
 *
 * @param array             $like 
 * @param int               $user_id 
 * @param Activitypub\mixed $state 
 * @param Activitypub\mixed $reaction 
 */
function my_activitypub_handled_like_callback( array $like, int $user_id, Activitypub\mixed $state, Activitypub\mixed $reaction ) {
    // Your code here.
}
add_action( 'activitypub_handled_like', 'my_activitypub_handled_like_callback', 10, 4 );
```

## Parameters

- *`array`* `$like` The Activity array.
- *`int`* `$user_id` The ID of the local blog user.
- *`Activitypub\mixed`* `$state` The state of the reaction.
- *`Activitypub\mixed`* `$reaction` The reaction object.

## Files

- [includes/handler/class-like.php:64](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-like.php#L64)
```php
do_action( 'activitypub_handled_like', $like, $user_id, $state, $reaction )
```



[← All Hooks](Hooks)
