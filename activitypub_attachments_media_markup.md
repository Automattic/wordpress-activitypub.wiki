
Filters the media markup for ActivityPub attachments.

Allows plugins to provide custom markup for attachments.
If this filter returns a non-empty string, it will be used instead of
the default block markup.

## Auto-generated Example

```php
/**
 * Filters the media markup for ActivityPub attachments.
 * 
 * Allows plugins to provide custom markup for attachments.
 * If this filter returns a non-empty string, it will be used instead of
 * the default block markup.
 *
 * @param string            $markup 
 * @param Activitypub\int[] $attachment_ids 
 * @return string The filtered value.
 */
function my_activitypub_attachments_media_markup_callback( string $markup, Activitypub\int[] $attachment_ids ) {
    // Your code here.
    return $markup;
}
add_filter( 'activitypub_attachments_media_markup', 'my_activitypub_attachments_media_markup_callback', 10, 2 );
```

## Parameters

- *`string`* `$markup` The custom markup. Default empty string.
- *`Activitypub\int[]`* `$attachment_ids` Array of attachment IDs.

## Files

- [includes/class-attachments.php:1207](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-attachments.php#L1207)
```php
\apply_filters( 'activitypub_attachments_media_markup', '', $attachment_ids )
```



[← All Hooks](Hooks)
