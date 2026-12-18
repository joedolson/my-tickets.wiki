## Auto-generated Example

```php
add_filter(
   'mt_custom_charges',
    function(
        int $int,
        $cart,
        string $offline
    ) {
        // Your code here.
        return $int;
    },
    10,
    3
);
```

## Parameters

- *`int`* `$int`
- `$cart`
- *`string`* `$offline` Other variable names: `$mt_gateway`

## Files

- [src/gateways/offline.php:113](https://github.com/joedolson/my-tickets/blob/master/src/gateways/offline.php#L113)
```php
apply_filters( 'mt_custom_charges', 0, $cart, 'offline' )
```

- [src/mt-cart.php:1312](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1312)
```php
apply_filters( 'mt_custom_charges', 0, $cart, $mt_gateway )
```



[← All Hooks](Hooks)
