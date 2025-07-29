
Filters the default blog username.

This filter allows developers to modify the default username that is
generated for the blog, which by default is the site's host name
without the 'www.' prefix.

## Auto-generated Example

```php
add_filter(
   'activitypub_default_blog_username',
    'my_activitypub_default_blog_username_callback'
);

function my_activitypub_default_blog_username_callback( $string_host_the_default_username ) {
    // Your code here.
    return $string_host_the_default_username;
}
```

## Parameters

- `$string_host_the_default_username` Other variable names: `$host`

## Files

- [includes/model/class-blog.php:187](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/model/class-blog.php#L187)
```php
apply_filters( 'activitypub_default_blog_username', $host )
```



[← All Hooks](Hooks)
