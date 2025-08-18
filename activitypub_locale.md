# activitypub_locale


Filter the locale of the post.

## Auto-generated Example

```php
/**
 * Filter the locale of the post.
 *
 * @param string            $lang 
 * @param Activitypub\mixed $item 
 * @return string The filtered locale of the post.
 */
function my_activitypub_locale_callback( string $lang, Activitypub\mixed $item ) {
    // Your code here.
    return $lang;
}
add_filter( 'activitypub_locale', 'my_activitypub_locale_callback', 10, 2 );
```

## Parameters

- *`string`* `$lang` The locale of the post.
- *`Activitypub\mixed`* `$item` The post object.

## Returns

`string` The filtered locale of the post.

## Files

- [includes/transformer/class-base.php:264](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L264)
```php
apply_filters( 'activitypub_locale', $lang, $this->item )
```



[← All Hooks](Hooks)
