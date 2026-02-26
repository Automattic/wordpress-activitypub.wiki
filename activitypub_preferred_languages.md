
Filters the preferred language codes for language map resolution.

## Auto-generated Example

```php
/**
 * Filters the preferred language codes for language map resolution.
 *
 * @param Activitypub\string[] $languages 
 * @param mixed $string 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_preferred_languages_callback( Activitypub\string[] $languages, string ) {
    // Your code here.
    return $languages;
}
add_filter( 'activitypub_preferred_languages', 'my_activitypub_preferred_languages_callback', 10, 2 );
```

## Parameters

- *`Activitypub\string[]`* `$languages` Preferred language codes in priority order.
- `string` $site_lang The site's primary language code. Other variable names: `$site_lang`

## Files

- [includes/rest/trait-language-map.php:156](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/trait-language-map.php#L156)
```php
\apply_filters( 'activitypub_preferred_languages', $languages, $site_lang )
```



[← All Hooks](Hooks)
