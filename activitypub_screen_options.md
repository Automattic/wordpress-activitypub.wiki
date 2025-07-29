
Filters Activitypub settings screen options.

## Auto-generated Example

```php
add_filter(
   'activitypub_screen_options',
    'my_activitypub_screen_options_callback'
);

function my_activitypub_screen_options_callback( Activitypub\string[] $screen_options ) {
    // Your code here.
    return $screen_options;
}
```

## Parameters

- *`Activitypub\string[]`* `$screen_options` Screen options. An array of user meta keys and screen option labels.

## Files

- [includes/wp-admin/class-screen-options.php:129](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-screen-options.php#L129)
```php
\apply_filters( 'activitypub_screen_options', $screen_options )
```



[← All Hooks](Hooks)
