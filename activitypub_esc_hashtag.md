
Allow defining your own custom hashtag generation rules.

## Auto-generated Example

```php
add_filter(
   'activitypub_esc_hashtag',
    'my_activitypub_esc_hashtag_callback',
    10,
    2
);

function my_activitypub_esc_hashtag_callback(
    string $hashtag,
    string $input
) {
    // Your code here.
    return $hashtag;
}
```

## Parameters

- *`string`* `$hashtag` The hashtag to be returned.
- *`string`* `$input` The original string.

## Files

- [includes/functions.php:286](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/functions.php#L286)
```php
apply_filters( 'activitypub_esc_hashtag', $hashtag, $input )
```



[← All Hooks](Hooks)
