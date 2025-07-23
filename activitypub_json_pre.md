
Fires before an ActivityPub object is generated and sent to the client.

## Auto-generated Example

```php
add_filter(
    'activitypub_json_pre',
    function ( Activitypub\object $object ) {
        // Your code here
        return $object;
    }
);
```

## Parameters

- *`Activitypub\object`* `$object` The ActivityPub object.

## Files

- [templates/activitypub-json.php:15](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/activitypub-json.php#L15)
```php
\do_action( 'activitypub_json_pre', $object )
```



[Hooks](Hooks)
