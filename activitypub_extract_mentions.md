
Filter the mentions in the post content.

## Auto-generated Example

```php
/**
 * Filter the mentions in the post content.
 *
 * @param array                         $mentions 
 * @param string                        $content 
 * @param Activitypub\Activity\Activity $item 
 * @return array The filtered list of mentions.
 */
function my_activitypub_extract_mentions_callback( array $mentions, string $content, Activitypub\Activity\Activity $item ) {
    // Your code here.
    return $mentions;
}
add_filter( 'activitypub_extract_mentions', 'my_activitypub_extract_mentions_callback', 10, 3 );
```

## Parameters

- *`array`* `$mentions` The mentions.
- *`string`* `$content` The post content.
- *`Activitypub\Activity\Activity`* `$item` The Activity object.

## Returns

`array` The filtered list of mentions.

## Files

- [includes/transformer/class-comment.php:243](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-comment.php#L243)
```php
\apply_filters( 'activitypub_extract_mentions', array(), $this->item->comment_content, $this->item )
```

- [includes/transformer/class-post.php:811](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L811)
```php
\apply_filters(
			'activitypub_extract_mentions',
			array(),
			$this->item->post_content . ' ' . $this->item->post_excerpt,
			$this->item
		)
```

- [includes/transformer/class-base.php:392](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-base.php#L392)
```php
\apply_filters(
			'activitypub_extract_mentions',
			array(),
			$content,
			$this->item
		)
```

- [includes/transformer/class-activity-object.php:69](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-activity-object.php#L69)
```php
\apply_filters(
			'activitypub_extract_mentions',
			array(),
			$this->item->get_content() . ' ' . $this->item->get_summary(),
			$this->item
		)
```



[← All Hooks](Hooks)
