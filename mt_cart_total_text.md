## Auto-generated Example

```php
add_filter(
   'mt_cart_total_text',
    function(
        string $total_,
        $mt_gateway
    ) {
        // Your code here.
        return $total_;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$total_`
- `$mt_gateway`

## Files

- [src/mt-cart.php:1308](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1308)
```php
apply_filters( 'mt_cart_total_text', __( 'Total:', 'my-tickets' ), $mt_gateway )
```



[← All Hooks](Hooks)
