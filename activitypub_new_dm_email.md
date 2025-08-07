
Fires at the bottom of the new direct message emails.

## Auto-generated Example

```php
add_action(
   'activitypub_new_dm_email',
    function( array $args ) {
        // Your code here.
    }
);
```

## Parameters

- *`array`* `$args` The template arguments.

## Files

- [templates/emails/new-dm.php:46](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/emails/new-dm.php#L46)
```php
do_action( 'activitypub_new_dm_email', $args )
```



[← All Hooks](Hooks)
