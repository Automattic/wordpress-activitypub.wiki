
Filters whether content negotiation should be forced.

## Auto-generated Example

```php
add_filter(
   'activitypub_should_negotiate_content',
    function( bool $return ) {
        // Your code here.
        return $return;
    }
);
```

## Parameters

- *`bool`* `$return` Whether content negotiation should be forced.

## Files

- [includes/class-query.php:333](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/class-query.php#L333)
```php
\apply_filters( 'activitypub_should_negotiate_content', $return )
```



[← All Hooks](Hooks)
