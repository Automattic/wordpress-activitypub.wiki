
Filters the ATproto DID served at /.well-known/atproto-did.

## Auto-generated Example

```php
/**
 * Filters the ATproto DID served at /.well-known/atproto-did.
 *
 * @param string $did 
 * @return string The filtered value.
 */
function my_atproto_did_callback( string $did ) {
    // Your code here.
    return $did;
}
add_filter( 'atproto_did', 'my_atproto_did_callback' );
```

## Parameters

- *`string`* `$did` The ATproto DID. Defaults to ATPROTO_DID constant or did:web:{hostname}.

## Files

- [snippets/atproto-did-for-bridgy-fed/atproto-did-for-bridgy-fed.php:76](https://github.com/Automattic/wordpress-activitypub/blob/trunk/snippets/atproto-did-for-bridgy-fed/atproto-did-for-bridgy-fed.php#L76)
```php
\apply_filters( 'atproto_did', $did )
```



[← All Hooks](Hooks)
