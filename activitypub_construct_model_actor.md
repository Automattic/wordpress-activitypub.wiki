
Fires when a model actor is constructed.

## Auto-generated Example

```php
/**
 * Fires when a model actor is constructed.
 *
 * @param Activitypub\User $this 
 * @return Activitypub\User The filtered value.
 */
function my_activitypub_construct_model_actor_callback( Activitypub\User $this ) {
    // Your code here.
    return $this;
}
add_filter( 'activitypub_construct_model_actor', 'my_activitypub_construct_model_actor_callback' );
```

## Parameters

- *`Activitypub\User`* `$this` The User object.

## Files

- [includes/model/class-blog.php:60](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-blog.php#L60)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```

- [includes/model/class-user.php:75](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-user.php#L75)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```



[← All Hooks](Hooks)
