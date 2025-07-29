
Filters the tabs displayed in the ActivityPub settings.

## Auto-generated Example

```php
add_filter(
   'activitypub_admin_settings_tabs',
    'my_activitypub_admin_settings_tabs_callback'
);

function my_activitypub_admin_settings_tabs_callback( array $settings_tabs ) {
    // Your code here.
    return $settings_tabs;
}
```

## Parameters

- *`array`* `$settings_tabs` The tabs to display.

## Files

- [includes/wp-admin/class-settings.php:381](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-settings.php#L381)
```php
\apply_filters( 'activitypub_admin_settings_tabs', $settings_tabs )
```



[← All Hooks](Hooks)
