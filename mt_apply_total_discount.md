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

- [src/mt-notifications.php:241](https://github.com/joedolson/my-tickets/blob/master/src/mt-notifications.php#L241)
```php
apply_filters( 'mt_apply_total_discount', $total, $payment_id )
```

- [src/mt-cart.php:1197](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1197)
```php
apply_filters( 'mt_apply_total_discount', $total, $payment_id )
```



[← All Hooks](Hooks)
