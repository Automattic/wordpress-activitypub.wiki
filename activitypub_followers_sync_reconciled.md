
Action triggered after reconciliation is complete.

## Auto-generated Example

```php
/**
 * Action triggered after reconciliation is complete.
 *
 * @param int    $user_id 
 * @param string $actor_url 
 */
function my_activitypub_followers_sync_reconciled_callback( int $user_id, string $actor_url ) {
    // Your code here.
}
add_action( 'activitypub_followers_sync_reconciled', 'my_activitypub_followers_sync_reconciled_callback', 10, 2 );
```

## Parameters

- *`int`* `$user_id` The local user ID that triggered the reconciliation.
- *`string`* `$actor_url` The remote actor URL.

## Files

- [includes/scheduler/class-collection-sync.php:107](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/scheduler/class-collection-sync.php#L107)
```php
\do_action( 'activitypub_followers_sync_reconciled', $user_id, $actor_url )
```



[← All Hooks](Hooks)
