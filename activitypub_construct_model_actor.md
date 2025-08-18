# activitypub_construct_model_actor


Fires when a model actor is constructed.

## Auto-generated Example

```php
/**
 * Fires when a model actor is constructed.
 *
 * @param Activitypub\Blog $this 
 * @return Activitypub\Blog The filtered value.
 */
function my_activitypub_construct_model_actor_callback( Activitypub\Blog $this ) {
    // Your code here.
    return $this;
}
add_filter( 'activitypub_construct_model_actor', 'my_activitypub_construct_model_actor_callback' );
```

## Parameters

- *`Activitypub\Blog`* `$this` The Blog model.

## Files

- [includes/model/class-user.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-user.php#L73)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```

- [includes/model/class-blog.php:58](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-blog.php#L58)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```



[← All Hooks](Hooks)
