
Filters the comment types that are federated.

Remove a type to keep it local, add a custom type to federate it.

## Auto-generated Example

```php
/**
 * Filters the comment types that are federated.
 * 
 * Remove a type to keep it local, add a custom type to federate it.
 *
 * @param Activitypub\string[] $allowed_types 
 * @param WP_Comment           $comment 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_allowed_comment_types_callback( Activitypub\string[] $allowed_types, WP_Comment $comment ) {
    // Your code here.
    return $allowed_types;
}
add_filter( 'activitypub_allowed_comment_types', 'my_activitypub_allowed_comment_types_callback', 10, 2 );
```

## Parameters

- *`Activitypub\string[]`* `$allowed_types` Comment type slugs that are federated.
- *`WP_Comment`* `$comment` The comment being processed.

## Files

- [includes/scheduler/class-comment.php:82](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/scheduler/class-comment.php#L82)
```php
\apply_filters( 'activitypub_allowed_comment_types', $allowed_types, $comment )
```



[← All Hooks](Hooks)
