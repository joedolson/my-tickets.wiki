## Auto-generated Example

```php
add_filter(
   'mt_custom_charges',
    function(
        int $int,
        $cart,
        string $mt_gateway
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
- *`string`* `$mt_gateway` Other variable names: `$offline`

## Files

- [src/mt-cart.php:1312](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1312)
```php
apply_filters( 'mt_custom_charges', 0, $cart, $mt_gateway )
```

- [src/gateways/offline.php:112](https://github.com/joedolson/my-tickets/blob/master/src/gateways/offline.php#L112)
```php
apply_filters( 'mt_custom_charges', 0, $cart, 'offline' )
```

- [src/gateways/offline.php:126](https://github.com/joedolson/my-tickets/blob/master/src/gateways/offline.php#L126)
```php
apply_filters( 'mt_custom_charges', 0, $cart, 'offline' )
```



[← All Hooks](Hooks)
