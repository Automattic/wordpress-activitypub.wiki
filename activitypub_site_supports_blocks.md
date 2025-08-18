# activitypub_site_supports_blocks


Allow plugins to disable block editor support,
thus disabling blocks registered by the ActivityPub plugin.

## Auto-generated Example

```php
/**
 * Allow plugins to disable block editor support,
 * thus disabling blocks registered by the ActivityPub plugin.
 *
 * @param Activitypub\boolean $supports_blocks 
 * @return Activitypub\boolean The filtered value.
 */
function my_activitypub_site_supports_blocks_callback( Activitypub\boolean $supports_blocks ) {
    // Your code here.
    return $supports_blocks;
}
add_filter( 'activitypub_site_supports_blocks', 'my_activitypub_site_supports_blocks_callback' );
```

## Parameters

- *`Activitypub\boolean`* `$supports_blocks` True if the site supports the block editor, false otherwise.

## Files

- [includes/functions.php:488](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L488)
```php
apply_filters( 'activitypub_site_supports_blocks', true )
```



[← All Hooks](Hooks)
