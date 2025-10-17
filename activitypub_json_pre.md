
Fires before an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
/**
 * Fires before an ActivityPub object is generated and sent to the client.
 *
 * @param Activitypub\Activitypub\Activity\Base_Object $object 
 * @return Activitypub\Activitypub\Activity\Base_Object The filtered value.
 */
function my_activitypub_json_pre_callback( Activitypub\Activitypub\Activity\Base_Object $object ) {
    // Your code here.
    return $object;
}
add_filter( 'activitypub_json_pre', 'my_activitypub_json_pre_callback' );
```

## Parameters

- *`Activitypub\Activitypub\Activity\Base_Object`* `$object` The ActivityPub object.

## Files

- [templates/activitypub-json.php:15](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L15)
```php
\do_action( 'activitypub_json_pre', $object )
```

- [templates/tombstone-json.php:17](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/tombstone-json.php#L17)
```php
\do_action( 'activitypub_json_pre', $object )
```



[← All Hooks](Hooks)
