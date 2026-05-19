## Auto-generated Example

```php
add_filter(
   'mt_payment_form_args',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [src/mt-cart.php:1257](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1257)
```php
apply_filters(
			'mt_payment_form_args',
			array(
				'cart'    => $cart,
				'total'   => $total,
				'payment' => $payment,
				'method'  => $ticket_method,
			)
		)
```



[← All Hooks](Hooks)
