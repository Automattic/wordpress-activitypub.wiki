
Filters the class that tells that a block's own markup is in its output.

## Auto-generated Example

```php
/**
 * Filters the class that tells that a block's own markup is in its output.
 *
 * @param string $class 
 * @param string $block_name 
 * @return string The filtered value.
 */
function my_activitypub_block_class_callback( string $class, string $block_name ) {
    // Your code here.
    return $class;
}
add_filter( 'activitypub_block_class', 'my_activitypub_block_class_callback', 10, 2 );
```

## Parameters

- *`string`* `$class` The class, by default the one WordPress generates for the block.
- *`string`* `$block_name` The block name.

## Files

- [includes/transformer/class-post.php:1038](https://github.com/Automattic/wordpress-activitypub/blob/trunk/includes/transformer/class-post.php#L1038)
```php
\apply_filters( 'activitypub_block_class', \wp_get_block_default_classname( $block['blockName'] ), $block['blockName'] )
```



[← All Hooks](Hooks)
