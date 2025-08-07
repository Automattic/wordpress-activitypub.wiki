
Filters the extra fields for an ActivityPub actor.

This filter allows developers to modify or add custom fields to an actor's
profile.

## Auto-generated Example

```php
add_filter(
   'activitypub_get_actor_extra_fields',
    function(
        WP_Post[] $fields,
        int $user_id
    ) {
        // Your code here.
        return $fields;
    },
    10,
    2
);
```

## Parameters

- *`WP_Post[]`* `$fields` Array of WP_Post objects representing the extra fields.
- *`int`* `$user_id` The ID of the user whose fields are being retrieved.

## Files

- [includes/collection/class-extra-fields.php:65](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/collection/class-extra-fields.php#L65)
```php
apply_filters( 'activitypub_get_actor_extra_fields', $fields, $user_id )
```



[← All Hooks](Hooks)
