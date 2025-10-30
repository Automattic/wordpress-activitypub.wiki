
Fires after an ActivityPub QuoteRequest activity has been handled.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub QuoteRequest activity has been handled.
 *
 * @param array             $activity 
 * @param Activitypub\int[] $user_ids 
 * @param bool              $success 
 * @param string            $content_policy 
 * @return array The filtered value.
 */
function my_activitypub_handled_quote_request_callback( array $activity, Activitypub\int[] $user_ids, bool $success, string $content_policy ) {
    // Your code here.
    return $activity;
}
add_filter( 'activitypub_handled_quote_request', 'my_activitypub_handled_quote_request_callback', 10, 4 );
```

## Parameters

- *`array`* `$activity` The ActivityPub activity data.
- *`Activitypub\int[]`* `$user_ids` The local user IDs.
- *`bool`* `$success` True on success, false otherwise.
- *`string`* `$content_policy` The content policy for the quoted post.

## Files

- [includes/handler/class-quote-request.php:82](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-quote-request.php#L82)
```php
\do_action( 'activitypub_handled_quote_request', $activity, (array) $user_ids, $state, $content_policy )
```



[← All Hooks](Hooks)
