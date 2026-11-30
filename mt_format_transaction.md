## Auto-generated Example

```php
add_filter(
   'mt_format_transaction',
    function(
        $post_meta,
        $post_meta
    ) {
        // Your code here.
        return $post_meta;
    },
    10,
    2
);
```

## Parameters

- `$post_meta`
- `$post_meta`

## Files

- [src/mt-cpt.php:356](https://github.com/joedolson/my-tickets/blob/master/src/mt-cpt.php#L356)
```php
apply_filters( 'mt_format_transaction', get_post_meta( $post_id, '_transaction_data', true ), get_post_meta( $post_id, '_gateway', true ) )
```



[← All Hooks](Hooks)
