## Auto-generated Example

```php
add_filter(
   'mt_gateway_button_text',
    function(
        string $complete_reservation,
        $gateway
    ) {
        // Your code here.
        return $complete_reservation;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$complete_reservation` Other variable names: `$make_payment_through_paypal`
- `$gateway`

## Files

- [src/gateways/offline.php:107](https://github.com/joedolson/my-tickets/blob/master/src/gateways/offline.php#L107)
```php
apply_filters( 'mt_gateway_button_text', __( 'Complete Reservation', 'my-tickets' ), $gateway )
```

- [src/gateways/paypal.php:286](https://github.com/joedolson/my-tickets/blob/master/src/gateways/paypal.php#L286)
```php
apply_filters( 'mt_gateway_button_text', __( 'Make Payment through PayPal', 'my-tickets' ), $gateway )
```



[← All Hooks](Hooks)
