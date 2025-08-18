# activitypub_preview_template


Filter the template used for the ActivityPub preview.

## Auto-generated Example

```php
/**
 * Filter the template used for the ActivityPub preview.
 *
 * @param string $activitypub_template 
 * @return string The filtered value.
 */
function my_activitypub_preview_template_callback( string $activitypub_template ) {
    // Your code here.
    return $activitypub_template;
}
add_filter( 'activitypub_preview_template', 'my_activitypub_preview_template_callback' );
```

## Parameters

- *`string`* `$activitypub_template` Absolute path to the template file.

## Files

- [includes/class-activitypub.php:132](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-activitypub.php#L132)
```php
apply_filters( 'activitypub_preview_template', ACTIVITYPUB_PLUGIN_DIR . '/templates/post-preview.php' )
```



[← All Hooks](Hooks)
