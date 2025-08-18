# activitypub_cleanup_remote_actors_number


Filter the number of remote Actors to clean up.

## Auto-generated Example

```php
/**
 * Filter the number of remote Actors to clean up.
 *
 * @param int $number 
 * @return int The filtered value.
 */
function my_activitypub_cleanup_remote_actors_number_callback( int $number ) {
    // Your code here.
    return $number;
}
add_filter( 'activitypub_cleanup_remote_actors_number', 'my_activitypub_cleanup_remote_actors_number_callback' );
```

## Parameters

- *`int`* `$number` The number of remote Actors to clean up.

## Files

- [includes/class-scheduler.php:191](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L191)
```php
apply_filters( 'activitypub_cleanup_remote_actors_number', $number )
```



[← All Hooks](Hooks)
