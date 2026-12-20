## Auto-generated Example

```php
add_filter(
   'mt_paypal_item_name',
    function(
        $sprintf_get_option_purchaser,
        $payment_id
    ) {
        // Your code here.
        return $sprintf_get_option_purchaser;
    },
    10,
    2
);
```

## Parameters

- `$sprintf_get_option_purchaser`
- `$payment_id`

## Files

- [src/gateways/paypal.php:239](https://github.com/joedolson/my-tickets/blob/master/src/gateways/paypal.php#L239)
```php
apply_filters( 'mt_paypal_item_name', sprintf( __( '%1$s Order from %2$s', 'my-tickets' ), get_option( 'blogname' ), $purchaser ), $payment_id )
```



[← All Hooks](Hooks)
