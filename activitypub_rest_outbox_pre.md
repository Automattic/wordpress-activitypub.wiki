
Action triggered prior to the ActivityPub profile being created and sent to the client.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_outbox_pre',
    'my_activitypub_rest_outbox_pre_callback'
);

function my_activitypub_rest_outbox_pre_callback( WP_REST_Request $request ) {
    // Your code here.
    return $request;
}
```

## Parameters

- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-outbox-controller.php:111](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L111)
```php
\do_action( 'activitypub_rest_outbox_pre', $request )
```



[← All Hooks](Hooks)
