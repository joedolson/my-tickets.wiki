## Auto-generated Example

```php
add_filter(
   'mt_apply_discounts',
    function(
        $total,
        $purchased,
        $payment_id
    ) {
        // Your code here.
        return $total;
    },
    10,
    3
);
```

## Parameters

- `$total`
- `$purchased`
- `$payment_id`

## Files

- [src/mt-cart-handler.php:783](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart-handler.php#L783)
```php
apply_filters( 'mt_apply_discounts', $total, $purchased, $payment_id )
```



[← All Hooks](Hooks)
