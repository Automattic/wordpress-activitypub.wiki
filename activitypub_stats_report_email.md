
Fires at the bottom of the stats report email.

## Auto-generated Example

```php
/**
 * Fires at the bottom of the stats report email.
 *
 * @param array $args 
 */
function my_activitypub_stats_report_email_callback( array $args ) {
    // Your code here.
}
add_action( 'activitypub_stats_report_email', 'my_activitypub_stats_report_email_callback' );
```

## Parameters

- *`array`* `$args` The stats data.

## Files

- [templates/emails/stats-report.php:226](https://github.com/Automattic/wordpress-activitypub/blob/trunk/templates/emails/stats-report.php#L226)
```php
do_action( 'activitypub_stats_report_email', $args )
```



[← All Hooks](Hooks)
