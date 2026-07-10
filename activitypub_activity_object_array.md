
Filter the array of the ActivityPub object.

## Auto-generated Example

```php
/**
 * Filter the array of the ActivityPub object.
 *
 * @param array                      $array 
 * @param string                     $class 
 * @param string                     $id 
 * @param Activitypub\Generic_Object $object 
 * @return array The filtered value.
 */
function my_activitypub_activity_object_array_callback( array $array, string $class, string $id, Activitypub\Generic_Object $object ) {
    // Your code here.
    return $array;
}
add_filter( 'activitypub_activity_object_array', 'my_activitypub_activity_object_array_callback', 10, 4 );
```

## Parameters

- *`array`* `$array` The array of the ActivityPub object.
- *`string`* `$class` The class of the ActivityPub object.
- *`string`* `$id` The ID of the ActivityPub object.
- *`Activitypub\Generic_Object`* `$object` The ActivityPub object.

## Files

- [includes/rest/class-application-controller.php:126](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-application-controller.php#L126)
```php
\apply_filters( 'activitypub_activity_object_array', $json, $class, $id, $object )
```

- [includes/activity/class-generic-object.php:295](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/activity/class-generic-object.php#L295)
```php
\apply_filters( 'activitypub_activity_object_array', $array, $class, $this->id, $this )
```



[← All Hooks](Hooks)
