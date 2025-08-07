
Fires when a model actor is constructed.

## Auto-generated Example

```php
add_filter(
   'activitypub_construct_model_actor',
    function( Activitypub\User $this ) {
        // Your code here.
        return $this;
    }
);
```

## Parameters

- *`Activitypub\User`* `$this` The User object.

## Files

- [includes/model/class-blog.php:58](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-blog.php#L58)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```

- [includes/model/class-user.php:73](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-user.php#L73)
```php
\do_action( 'activitypub_construct_model_actor', $this )
```



[← All Hooks](Hooks)
