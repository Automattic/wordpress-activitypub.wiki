
Filters whether the current user is allowed to act as the blog actor.

Defaults to true for users with the `manage_options` capability (administrators).
Filter to broaden the allow-list, for example to editors on multi-author sites.

Security note: returning a static `true` (e.g. via `__return_true`) grants
EVERY authenticated user the right to post as, read private outbox items of,
and view stats for the blog actor. Always inspect the current user inside
the callback (`current_user_can()`, role, allowlist) before returning `true`.

## Auto-generated Example

```php
/**
 * Filters whether the current user is allowed to act as the blog actor.
 * 
 * Defaults to true for users with the `manage_options` capability (administrators).
 * Filter to broaden the allow-list, for example to editors on multi-author sites.
 * 
 * Security note: returning a static `true` (e.g. via `__return_true`) grants
 * EVERY authenticated user the right to post as, read private outbox items of,
 * and view stats for the blog actor. Always inspect the current user inside
 * the callback (`current_user_can()`, role, allowlist) before returning `true`.
 *
 * @param bool $can_act_as_blog 
 * @return bool The filtered value.
 */
function my_activitypub_user_can_act_as_blog_callback( bool $can_act_as_blog ) {
    // Your code here.
    return $can_act_as_blog;
}
add_filter( 'activitypub_user_can_act_as_blog', 'my_activitypub_user_can_act_as_blog_callback' );
```

## Parameters

- *`bool`* `$can_act_as_blog` Whether the current user can act as the blog actor.

## Files

- [includes/functions-user.php:155](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-user.php#L155)
```php
\apply_filters( 'activitypub_user_can_act_as_blog', \current_user_can( 'manage_options' ) )
```



[← All Hooks](Hooks)
