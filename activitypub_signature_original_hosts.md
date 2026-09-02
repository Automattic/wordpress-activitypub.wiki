
Filters the hosts a signature may legitimately have been made out to.

Sites whose proxy terminates on a name that is neither `home_url()` nor
`site_url()` add it here. Write them the way they appear in a URL; they are
folded before they are compared.

## Auto-generated Example

```php
/**
 * Filters the hosts a signature may legitimately have been made out to.
 * 
 * Sites whose proxy terminates on a name that is neither `home_url()` nor
 * `site_url()` add it here. Write them the way they appear in a URL; they are
 * folded before they are compared.
 *
 * @param Activitypub\string[] $hosts 
 * @return Activitypub\string[] The filtered value.
 */
function my_activitypub_signature_original_hosts_callback( Activitypub\string[] $hosts ) {
    // Your code here.
    return $hosts;
}
add_filter( 'activitypub_signature_original_hosts', 'my_activitypub_signature_original_hosts_callback' );
```

## Parameters

- *`Activitypub\string[]`* `$hosts` Hosts this site answers on.

## Files

- [includes/signature/class-http-signature-draft.php:314](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/signature/class-http-signature-draft.php#L314)
```php
\apply_filters(
					'activitypub_signature_original_hosts',
					array(
						home_host(),
						\wp_parse_url( \site_url(), \PHP_URL_HOST ),
					)
				)
```



[← All Hooks](Hooks)
