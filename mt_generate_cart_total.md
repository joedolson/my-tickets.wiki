## Auto-generated Example

```php
add_filter(
   'mt_generate_cart_total',
    function(
        $mt_total_cart,
        $cart
    ) {
        // Your code here.
        return $mt_total_cart;
    },
    10,
    2
);
```

## Parameters

- `$mt_total_cart`
- `$cart`

## Files

- [src/mt-cart.php:855](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L855)
```php
apply_filters( 'mt_generate_cart_total', mt_total_cart( $cart ), $cart )
```



[← All Hooks](Hooks)
