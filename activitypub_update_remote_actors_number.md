
Filter the number of remote Actors to update.

## Auto-generated Example

```php
add_filter(
   'activitypub_update_remote_actors_number',
    function( int $number ) {
        // Your code here.
        return $number;
    }
);
```

## Parameters

- *`int`* `$number` The number of remote Actors to update.

## Files

- [includes/class-scheduler.php:158](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-scheduler.php#L158)
```php
apply_filters( 'activitypub_update_remote_actors_number', $number )
```



[← All Hooks](Hooks)
