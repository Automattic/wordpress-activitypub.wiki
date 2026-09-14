
Filters the list of language codes to detect in post tags.

Each entry should be an ISO 639-1 two-letter language code
that you use as a tag slug on your site.

## Auto-generated Example

```php
/**
 * Filters the list of language codes to detect in post tags.
 * 
 * Each entry should be an ISO 639-1 two-letter language code
 * that you use as a tag slug on your site.
 *
 * @param Activitypub\string[] $language_codes 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_snippet_locale_from_tags_codes_callback( Activitypub\string[] $language_codes ) {
    // Your code here.
    return $language_codes;
}
add_filter( 'activitypub_snippet_locale_from_tags_codes', 'my_activitypub_snippet_locale_from_tags_codes_callback' );
```

## Parameters

- *`Activitypub\string[]`* `$language_codes` Array of language code strings to look for in tags.

## Files

- [snippets/locale-from-tags/locale-from-tags.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/snippets/locale-from-tags/locale-from-tags.php#L60)
```php
\apply_filters(
		'activitypub_snippet_locale_from_tags_codes',
		array( 'en', 'fr', 'de', 'es', 'it', 'pt', 'nl', 'ja', 'zh', 'ko' )
	)
```



[← All Hooks](Hooks)
