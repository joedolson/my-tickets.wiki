## Auto-generated Example

```php
add_filter(
   'mt_filter_custom_field_output',
    function(
        $custom_fields,
        $cart,
        $context
    ) {
        // Your code here.
        return $custom_fields;
    },
    10,
    3
);
```

## Parameters

- `$custom_fields`
- `$cart`
- `$context`

## Files

- [src/mt-cart.php:161](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L161)
```php
apply_filters( 'mt_filter_custom_field_output', $custom_fields, $cart, $context )
```



[← All Hooks](Hooks)
