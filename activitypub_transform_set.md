
Filter the value before it is set to the Activity-Object `$activity_object`.

## Auto-generated Example

```php
/**
 * Filter the value before it is set to the Activity-Object `$activity_object`.
 *
 * @param mixed  $value 
 * @param string $var 
 * @param mixed  $item 
 * @return mixed The filtered value.
 */
function my_activitypub_transform_set_callback( mixed $value, string $var, mixed $item ) {
    // Your code here.
    return $value;
}
add_filter( 'activitypub_transform_set', 'my_activitypub_transform_set_callback', 10, 3 );
```

## Parameters

- *`mixed`* `$value` The value that should be set.
- *`string`* `$var` The variable name.
- *`mixed`* `$item` The Object.

## Files

- [includes/transformer/class-base.php:132](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L132)
```php
\apply_filters( 'activitypub_transform_set', $value, $var, $this->item )
```



[← All Hooks](Hooks)
