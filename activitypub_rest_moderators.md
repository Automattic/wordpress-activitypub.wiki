
Filter the list of moderators.

## Auto-generated Example

```php
add_filter(
   'activitypub_rest_moderators',
    'my_activitypub_rest_moderators_callback'
);

function my_activitypub_rest_moderators_callback( array $actors ) {
    // Your code here.
    return $actors;
}
```

## Parameters

- *`array`* `$actors` The list of moderators.

## Files

- [includes/rest/class-moderators-controller.php:70](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/rest/class-moderators-controller.php#L70)
```php
apply_filters( 'activitypub_rest_moderators', $actors )
```



[← All Hooks](Hooks)
