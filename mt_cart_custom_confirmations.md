
Filter cart custom field confirmations when generating the payment confirmation screen.

## Auto-generated Example

```php
add_filter(
   'mt_cart_custom_confirmations',
    function(
        array $fields,
        array $cart,
        string $gateway
    ) {
        // Your code here.
        return $fields;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$fields` Array of custom field confirmation list items.
- *`array`* `$cart` Shopping cart contents.
- *`string`* `$gateway` Gateway in use.

## Returns

`array` 

## Files

- [src/mt-cart.php:1314](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1314)
```php
apply_filters( 'mt_cart_custom_confirmations', array(), $cart, $mt_gateway )
```



[← All Hooks](Hooks)
