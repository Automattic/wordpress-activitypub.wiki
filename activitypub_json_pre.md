
Fires before an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
/**
 * Fires before an ActivityPub object is generated and sent to the client.
 *
 * @param object $object 
 * @return object The filtered value.
 */
function my_activitypub_json_pre_callback( object $object ) {
    // Your code here.
    return $object;
}
add_filter( 'activitypub_json_pre', 'my_activitypub_json_pre_callback' );
```

## Parameters

- *`object`* `$object` The ActivityPub object.

## Files

- [templates/tombstone-json.php:17](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/tombstone-json.php#L17)
```php
\do_action( 'activitypub_json_pre', $object )
```

- [templates/activitypub-json.php:15](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L15)
```php
\do_action( 'activitypub_json_pre', $object )
```



[← All Hooks](Hooks)
