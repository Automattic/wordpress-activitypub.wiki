
Options to be passed to json_encode().

## Auto-generated Example

```php
add_filter(
   'activitypub_json_encode_options',
    'my_activitypub_json_encode_options_callback'
);

function my_activitypub_json_encode_options_callback( int $options ) {
    // Your code here.
    return $options;
}
```

## Parameters

- *`int`* `$options` The current options flags.

## Files

- [includes/activity/class-generic-object.php:357](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/activity/class-generic-object.php#L357)
```php
\apply_filters( 'activitypub_json_encode_options', $options )
```



[← All Hooks](Hooks)
