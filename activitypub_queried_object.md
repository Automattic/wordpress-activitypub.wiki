
Filters the queried object.

## Auto-generated Example

```php
add_filter(
   'activitypub_queried_object',
    'my_activitypub_queried_object_callback'
);

function my_activitypub_queried_object_callback( WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment $queried_object = null ) {
    // Your code here.
    return null;
}
```

## Parameters

- *`WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment|null`* `$queried_object` The queried object.

## Files

- [includes/class-query.php:210](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-query.php#L210)
```php
apply_filters( 'activitypub_queried_object', $queried_object )
```



[← All Hooks](Hooks)
