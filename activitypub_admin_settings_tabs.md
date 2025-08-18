# activitypub_admin_settings_tabs


Filters the tabs displayed in the ActivityPub settings.

## Auto-generated Example

```php
/**
 * Filters the tabs displayed in the ActivityPub settings.
 *
 * @param array $settings_tabs 
 * @return array The filtered value.
 */
function my_activitypub_admin_settings_tabs_callback( array $settings_tabs ) {
    // Your code here.
    return $settings_tabs;
}
add_filter( 'activitypub_admin_settings_tabs', 'my_activitypub_admin_settings_tabs_callback' );
```

## Parameters

- *`array`* `$settings_tabs` The tabs to display.

## Files

- [includes/wp-admin/class-settings.php:403](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/wp-admin/class-settings.php#L403)
```php
\apply_filters( 'activitypub_admin_settings_tabs', $settings_tabs )
```



[← All Hooks](Hooks)
