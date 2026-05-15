## Auto-generated Example

```php
add_filter(
   'mt_update_cart_field_handler',
    function(
        $saved,
        $post
    ) {
        // Your code here.
        return $saved;
    },
    10,
    2
);
```

## Parameters

- `$saved`
- `$post`

## Files

- [src/mt-ajax.php:38](https://github.com/joedolson/my-tickets/blob/master/src/mt-ajax.php#L38)
```php
apply_filters( 'mt_update_cart_field_handler', $saved, $post )
```



[← All Hooks](Hooks)
