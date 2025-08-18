# activitypub_update_remote_actors_number


Filter the number of remote Actors to update.

## Auto-generated Example

```php
/**
 * Filter the number of remote Actors to update.
 *
 * @param int $number 
 * @return int The filtered value.
 */
function my_activitypub_update_remote_actors_number_callback( int $number ) {
    // Your code here.
    return $number;
}
add_filter( 'activitypub_update_remote_actors_number', 'my_activitypub_update_remote_actors_number_callback' );
```

## Parameters

- *`int`* `$number` The number of remote Actors to update.

## Files

- [includes/class-scheduler.php:158](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L158)
```php
apply_filters( 'activitypub_update_remote_actors_number', $number )
```



[← All Hooks](Hooks)
