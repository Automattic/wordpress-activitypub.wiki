
This filter is documented in includes/cache/class-stats-image.php

## Auto-generated Example

```php
/**
 * This filter is documented in includes/cache/class-stats-image.php.
 *
 * @param string $url 
 * @param int    $user_id 
 * @param int    $year 
 * @return string The filtered value.
 */
function my_activitypub_stats_image_url_callback( string $url, int $user_id, int $year ) {
    // Your code here.
    return $url;
}
add_filter( 'activitypub_stats_image_url', 'my_activitypub_stats_image_url_callback', 10, 3 );
```

## Parameters

- *`string`* `$url` The image URL.
- *`int`* `$user_id` The user ID.
- *`int`* `$year` The year.

## Files

- [includes/cache/class-stats-image.php:114](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/cache/class-stats-image.php#L114)
```php
\apply_filters( 'activitypub_stats_image_url', $url, $user_id, $year )
```

- [includes/cache/class-stats-image.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/cache/class-stats-image.php#L128)
```php
\apply_filters( 'activitypub_stats_image_url', $url, $user_id, $year )
```

- [includes/cache/class-stats-image.php:141](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/cache/class-stats-image.php#L141)
```php
\apply_filters( 'activitypub_stats_image_url', $url, $user_id, $year )
```



[← All Hooks](Hooks)
