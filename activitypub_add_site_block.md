
Fired when a domain or keyword is blocked site-wide.

## Auto-generated Example

```php
/**
 * Fired when a domain or keyword is blocked site-wide.
 *
 * @param string $value 
 * @param string $type 
 */
function my_activitypub_add_site_block_callback( string $value, string $type ) {
    // Your code here.
}
add_action( 'activitypub_add_site_block', 'my_activitypub_add_site_block_callback', 10, 2 );
```

## Parameters

- *`string`* `$value` The blocked domain or keyword.
- *`string`* `$type` The block type (actor, domain, keyword).

## Files

- [includes/class-moderation.php:340](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-moderation.php#L340)
```php
\do_action( 'activitypub_add_site_block', $value, $type )
```

- [includes/class-moderation.php:378](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-moderation.php#L378)
```php
\do_action( 'activitypub_add_site_block', $value, $type )
```



[← All Hooks](Hooks)
