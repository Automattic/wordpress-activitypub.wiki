
Fires after a quote comment has been deleted and Reject activity sent.

## Auto-generated Example

```php
/**
 * Fires after a quote comment has been deleted and Reject activity sent.
 *
 * @param int    $comment_id 
 * @param int    $post_id 
 * @param string $instrument_url 
 * @param array  $activity_object 
 */
function my_activitypub_quote_comment_deleted_callback( int $comment_id, int $post_id, string $instrument_url, array $activity_object ) {
    // Your code here.
}
add_action( 'activitypub_quote_comment_deleted', 'my_activitypub_quote_comment_deleted_callback', 10, 4 );
```

## Parameters

- *`int`* `$comment_id` The deleted comment ID.
- *`int`* `$post_id` The post ID that was quoted.
- *`string`* `$instrument_url` The instrument URL (quote post).
- *`array`* `$activity_object` The QuoteRequest activity that was rejected.

## Files

- [includes/handler/class-quote-request.php:194](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-quote-request.php#L194)
```php
\do_action( 'activitypub_quote_comment_deleted', $comment_id, $post_id, $instrument_url, $activity_object )
```



[← All Hooks](Hooks)
