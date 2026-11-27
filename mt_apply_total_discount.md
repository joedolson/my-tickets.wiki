## Auto-generated Example

```php
add_filter(
   'mt_apply_total_discount',
    function(
        $total,
        $payment_id
    ) {
        // Your code here.
        return $total;
    },
    10,
    2
);
```

## Parameters

- `$total`
- `$payment_id`

## Files

- [src/mt-cart.php:1228](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1228)
```php
apply_filters( 'mt_apply_total_discount', $total, $payment_id )
```

- [src/mt-notifications.php:239](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L239)
```php
apply_filters( 'mt_apply_total_discount', $total, $payment_id )
```



[← All Hooks](Hooks)
