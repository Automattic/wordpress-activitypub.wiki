# activitypub_queried_object


Filters the queried object.

## Auto-generated Example

```php
/**
 * Filters the queried object.
 *
 * @param WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment $queried_object 
 * @return WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment The filtered value.
 */
function my_activitypub_queried_object_callback( WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment $queried_object = null ) {
    // Your code here.
    return null;
}
add_filter( 'activitypub_queried_object', 'my_activitypub_queried_object_callback' );
```

## Parameters

- *`WP_Term|\WP_Post_Type|\WP_Post|\WP_User|\WP_Comment|null`* `$queried_object` The queried object.

## Files

- [includes/class-query.php:210](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-query.php#L210)
```php
apply_filters( 'activitypub_queried_object', $queried_object )
```



[← All Hooks](Hooks)
