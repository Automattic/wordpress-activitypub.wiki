
This filter is documented in includes/activity/class-generic-object.php

## Auto-generated Example

```php
/**
 * This filter is documented in includes/activity/class-generic-object.php.
 *
 * @param array                      $array 
 * @param string                     $class 
 * @param string                     $id 
 * @param Activitypub\Generic_Object $object 
 * @return array The filtered array of the ActivityPub object.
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

## Returns

`array` The filtered array of the ActivityPub object.

## Files

- [includes/activity/class-generic-object.php:300](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/activity/class-generic-object.php#L300)
```php
\apply_filters( 'activitypub_activity_object_array', $array, $class, $this->id, $this )
```

- [includes/rest/class-application-controller.php:128](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-application-controller.php#L128)
```php
\apply_filters( 'activitypub_activity_object_array', $json, $class, $id, $object )
```



[← All Hooks](Hooks)
