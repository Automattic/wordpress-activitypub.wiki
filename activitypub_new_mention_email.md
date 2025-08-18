# activitypub_new_mention_email


Fires at the bottom of the new mention emails.

## Auto-generated Example

```php
/**
 * Fires at the bottom of the new mention emails.
 *
 * @param array $args 
 */
function my_activitypub_new_mention_email_callback( array $args ) {
    // Your code here.
}
add_action( 'activitypub_new_mention_email', 'my_activitypub_new_mention_email_callback' );
```

## Parameters

- *`array`* `$args` The template arguments.

## Files

- [templates/emails/new-mention.php:65](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/emails/new-mention.php#L65)
```php
do_action( 'activitypub_new_mention_email', $args )
```



[← All Hooks](Hooks)
