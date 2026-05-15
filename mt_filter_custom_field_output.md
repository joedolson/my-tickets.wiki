## Auto-generated Example

```php
add_filter(
   'mt_filter_custom_field_output',
    function(
        $custom_fields,
        $cart
    ) {
        // Your code here.
        return $custom_fields;
    },
    10,
    2
);
```

## Parameters

- `$custom_fields`
- `$cart`

## Files

- [src/mt-cart.php:152](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L152)
```php
apply_filters( 'mt_filter_custom_field_output', $custom_fields, $cart )
```



[← All Hooks](Hooks)
