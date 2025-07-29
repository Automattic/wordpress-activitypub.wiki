
Filters the actor types.

## Auto-generated Example

```php
add_filter(
   'activitypub_actor_types',
    'my_activitypub_actor_types_callback'
);

function my_activitypub_actor_types_callback( array $types ) {
    // Your code here.
    return $types;
}
```

## Parameters

- *`array`* `$types` The actor types.

## Files

- [includes/functions.php:1654](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1654)
```php
apply_filters( 'activitypub_actor_types', Actor::TYPES )
```



[← All Hooks](Hooks)
