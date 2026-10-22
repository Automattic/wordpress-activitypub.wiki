
Fires after an ActivityPub FeatureRequest activity has been answered.

Not fired when the featured collection cannot be fetched, since the request is dropped unanswered.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub FeatureRequest activity has been answered.
 * 
 * Not fired when the featured collection cannot be fetched, since the request is dropped unanswered.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $state 
 * @param string            $policy 
 */
function my_activitypub_handled_feature_request_callback( array $activity, Activitypub\int[] $user_ids, bool $state, string $policy ) {
    // Your code here.
}
add_action( 'activitypub_handled_feature_request', 'my_activitypub_handled_feature_request_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$state` True on accept, false otherwise.
- *`string`* `$policy` The active site policy.

## Files

- [includes/handler/class-feature-request.php:142](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-feature-request.php#L142)
```php
\do_action( 'activitypub_handled_feature_request', $activity, (array) $user_ids, $state, $policy )
```



[← All Hooks](Hooks)
