# activitypub_rest_outbox_item_error


Action triggered when an outbox item is not a WP_Post.

## Auto-generated Example

```php
/**
 * Action triggered when an outbox item is not a WP_Post.
 *
 * @param Activitypub\mixed $outbox_item 
 * @param array             $args 
 * @param array             $query_result 
 * @param WP_REST_Request   $request 
 */
function my_activitypub_rest_outbox_item_error_callback( Activitypub\mixed $outbox_item, array $args, array $query_result, WP_REST_Request $request ) {
    // Your code here.
}
add_action( 'activitypub_rest_outbox_item_error', 'my_activitypub_rest_outbox_item_error_callback', 10, 4 );
```

## Parameters

- *`Activitypub\mixed`* `$outbox_item` The outbox item.
- *`array`* `$args` The arguments used to query the outbox.
- *`array`* `$query_result` The result of the query.
- *`WP_REST_Request`* `$request` The request object.

## Files

- [includes/rest/class-outbox-controller.php:192](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-outbox-controller.php#L192)
```php
do_action( 'activitypub_rest_outbox_item_error', $outbox_item, $args, $query_result, $request )
```



[← All Hooks](Hooks)
