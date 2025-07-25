
Filter the mentions in the post content.

## Auto-generated Example

```php
add_filter(
    'activitypub_extract_mentions',
    function (
        array $mentions,
        string $content,
        WP_Post $post
    ) {
        // Your code here
        return $mentions;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$mentions` The mentions.
- *`string`* `$content` The post content.
- *`WP_Post`* `$post` The post object.

## Returns

`array` The filtered mentions.

## Files

- [includes/transformer/class-base.php:369](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L369)
```php
apply_filters(
			'activitypub_extract_mentions',
			array(),
			$content,
			$this->item
		)
```

- [includes/transformer/class-comment.php:242](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L242)
```php
apply_filters( 'activitypub_extract_mentions', array(), $this->item->comment_content, $this->item )
```

- [includes/transformer/class-post.php:677](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L677)
```php
apply_filters(
			'activitypub_extract_mentions',
			array(),
			$this->item->post_content . ' ' . $this->item->post_excerpt,
			$this->item
		)
```

- [includes/transformer/class-activity-object.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-activity-object.php#L69)
```php
apply_filters(
			'activitypub_extract_mentions',
			array(),
			$this->item->get_content() . ' ' . $this->item->get_summary(),
			$this->item
		)
```



[Hooks](Hooks)
