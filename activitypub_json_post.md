
Fires after an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub object is generated and sent to the client.
 *
 * @param Activitypub\Activitypub\Activity\Base_Object $object 
 * @return Activitypub\Activitypub\Activity\Base_Object The filtered value.
 */
function my_activitypub_json_post_callback( Activitypub\Activitypub\Activity\Base_Object $object ) {
    // Your code here.
    return $object;
}
add_filter( 'activitypub_json_post', 'my_activitypub_json_post_callback' );
```

## Parameters

- *`Activitypub\Activitypub\Activity\Base_Object`* `$object` The ActivityPub object.

## Files

- [templates/activitypub-json.php:25](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L25)
```php
\do_action( 'activitypub_json_post', $object )
```

- [templates/tombstone-json.php:27](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/tombstone-json.php#L27)
```php
\do_action( 'activitypub_json_post', $object )
```



[← All Hooks](Hooks)
