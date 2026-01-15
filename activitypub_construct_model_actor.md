
Fires when a model actor is constructed.

## Auto-generated Example

```php
/**
 * Fires when a model actor is constructed.
 *
 * @param Activitypub\User $this 
 */
function my_activitypub_construct_model_actor_callback( Activitypub\User $this ) {
    // Your code here.
}
add_action( 'activitypub_construct_model_actor', 'my_activitypub_construct_model_actor_callback' );
```

## Parameters

- *`Activitypub\User`* `$this` The User object.

## Files

- [includes/model/class-blog.php:61](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-blog.php#L61)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```

- [includes/model/class-user.php:76](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-user.php#L76)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```



[← All Hooks](Hooks)
