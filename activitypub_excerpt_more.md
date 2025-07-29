
Filters the excerpt more value.

## Auto-generated Example

```php
add_filter(
   'activitypub_excerpt_more',
    'my_activitypub_excerpt_more_callback'
);

function my_activitypub_excerpt_more_callback( string $excerpt_more ) {
    // Your code here.
    return $excerpt_more;
}
```

## Parameters

- *`string`* `$excerpt_more` The excerpt more.

## Files

- [includes/functions.php:1201](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L1201)
```php
\apply_filters( 'activitypub_excerpt_more', '[…]' )
```



[← All Hooks](Hooks)
