
Fires after an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
/**
 * Fires after an ActivityPub object is generated and sent to the client.
 *
 * @param Activitypub\Activitypub\Activity\Base_Object $object 
 */
function my_activitypub_json_post_callback( Activitypub\Activitypub\Activity\Base_Object $object ) {
    // Your code here.
}
add_action( 'activitypub_json_post', 'my_activitypub_json_post_callback' );
```

## Parameters

- *`Activitypub\Activitypub\Activity\Base_Object`* `$object` The ActivityPub object.

## Files

- [templates/activitypub-json.php:25](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L25)
```php
\do_action( 'activitypub_json_post', $object )
```

- [templates/tombstone-json.php:51](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/tombstone-json.php#L51)
```php
\do_action( 'activitypub_json_post', $object )
```



[← All Hooks](Hooks)
