
Fires before an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
/**
 * Fires before an ActivityPub object is generated and sent to the client.
 *
 * @param object $object 
 */
function my_activitypub_json_pre_callback( object $object ) {
    // Your code here.
}
add_action( 'activitypub_json_pre', 'my_activitypub_json_pre_callback' );
```

## Parameters

- *`object`* `$object` The ActivityPub object.

## Files

- [templates/tombstone-json.php:41](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/tombstone-json.php#L41)
```php
\do_action( 'activitypub_json_pre', $object )
```

- [templates/activitypub-json.php:15](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L15)
```php
\do_action( 'activitypub_json_pre', $object )
```



[← All Hooks](Hooks)
