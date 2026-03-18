
Fires after annual statistics have been compiled for all users.

## Auto-generated Example

```php
/**
 * Fires after annual statistics have been compiled for all users.
 *
 * @param int $year 
 */
function my_activitypub_annual_stats_compiled_callback( int $year ) {
    // Your code here.
}
add_action( 'activitypub_annual_stats_compiled', 'my_activitypub_annual_stats_compiled_callback' );
```

## Parameters

- *`int`* `$year` The year of the compiled stats.

## Files

- [includes/scheduler/class-statistics.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/scheduler/class-statistics.php#L91)
```php
\do_action( 'activitypub_annual_stats_compiled', $year )
```



[← All Hooks](Hooks)
