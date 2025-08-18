# activitypub_actor_extra_fields_limit


Filters the number of extra fields to retrieve for an ActivityPub actor.

## Auto-generated Example

```php
/**
 * Filters the number of extra fields to retrieve for an ActivityPub actor.
 *
 * @param int $limit 
 * @return int The filtered value.
 */
function my_activitypub_actor_extra_fields_limit_callback( int $limit ) {
    // Your code here.
    return $limit;
}
add_filter( 'activitypub_actor_extra_fields_limit', 'my_activitypub_actor_extra_fields_limit_callback' );
```

## Parameters

- *`int`* `$limit` The number of extra fields to retrieve. Default 20.

## Files

- [includes/collection/class-extra-fields.php:49](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-extra-fields.php#L49)
```php
apply_filters( 'activitypub_actor_extra_fields_limit', 20 )
```



[← All Hooks](Hooks)
