
Filters the minimum number of characters required before actors are searched.

## Auto-generated Example

```php
/**
 * Filters the minimum number of characters required before actors are searched.
 *
 * @param int $min_length 
 * @return int The filtered value.
 */
function my_activitypub_actor_autocomplete_min_length_callback( int $min_length ) {
    // Your code here.
    return $min_length;
}
add_filter( 'activitypub_actor_autocomplete_min_length', 'my_activitypub_actor_autocomplete_min_length_callback' );
```

## Parameters

- *`int`* `$min_length` The minimum query length. Default 2.

## Files

- [includes/rest/class-actor-autocomplete-controller.php:91](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actor-autocomplete-controller.php#L91)
```php
\apply_filters( 'activitypub_actor_autocomplete_min_length', 2 )
```



[← All Hooks](Hooks)
