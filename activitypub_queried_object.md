
Filters the queried object.

## Auto-generated Example

```php
add_filter(
    'activitypub_queried_object',
    function ( WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment $queried_object = null ) {
        // Your code here
        return $queried_object;
    }
);
```

## Parameters

- *`WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment|null`* `$queried_object` The queried object.

## Files

- [includes/class-query.php:210](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-query.php#L210)
```php
apply_filters( 'activitypub_queried_object', $queried_object )
```



[Hooks](Hooks)
