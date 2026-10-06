
Filters the actor types.

## Auto-generated Example

```php
/**
 * Filters the actor types.
 *
 * @param array $types 
 * @return array The filtered value.
 */
function my_activitypub_actor_types_callback( array $types ) {
    // Your code here.
    return $types;
}
add_filter( 'activitypub_actor_types', 'my_activitypub_actor_types_callback' );
```

## Parameters

- *`array`* `$types` The actor types.

## Files

- [includes/functions-activity.php:454](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-activity.php#L454)
```php
\apply_filters( 'activitypub_actor_types', Actor::TYPES )
```



[← All Hooks](Hooks)
