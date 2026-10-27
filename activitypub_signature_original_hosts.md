
Filters the hosts a signature may legitimately have been made out to.

Sites reached under a name other than `home_url()`, for example behind a proxy, add it
here. Write them the way they appear in a URL; they are folded before they are compared.

## Auto-generated Example

```php
/**
 * Filters the hosts a signature may legitimately have been made out to.
 * 
 * Sites reached under a name other than `home_url()`, for example behind a proxy, add it
 * here. Write them the way they appear in a URL; they are folded before they are compared.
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

- [includes/functions-url.php:192](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions-url.php#L192)
```php
\apply_filters( 'activitypub_signature_original_hosts', array( home_host() ) )
```



[← All Hooks](Hooks)
