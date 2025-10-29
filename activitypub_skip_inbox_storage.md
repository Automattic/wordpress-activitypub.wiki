
Filter to skip inbox storage.

Skip inbox storage for debugging purposes or to reduce load for
certain Activity-Types, like "Delete".

## Auto-generated Example

```php
/**
 * Filter to skip inbox storage.
 * 
 * Skip inbox storage for debugging purposes or to reduce load for
 * certain Activity-Types, like "Delete".
 *
 * @param bool  $skip 
 * @param array $data 
 * @return bool Whether to skip inbox storage.
 */
function my_activitypub_skip_inbox_storage_callback( bool $skip, array $data ) {
    // Your code here.
    return $skip;
}
add_filter( 'activitypub_skip_inbox_storage', 'my_activitypub_skip_inbox_storage_callback', 10, 2 );
```

## Parameters

- *`bool`* `$skip` Whether to skip inbox storage.
- *`array`* `$data` The activity data array.

## Returns

`bool` Whether to skip inbox storage.

## Files

- [includes/rest/class-actors-inbox-controller.php:213](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-actors-inbox-controller.php#L213)
```php
\apply_filters( 'activitypub_skip_inbox_storage', false, $data )
```

- [includes/rest/class-inbox-controller.php:245](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-inbox-controller.php#L245)
```php
\apply_filters( 'activitypub_skip_inbox_storage', false, $data )
```

- [includes/handler/class-inbox.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/handler/class-inbox.php#L73)
```php
\apply_filters( 'activitypub_skip_inbox_storage', false, $data )
```



[← All Hooks](Hooks)
