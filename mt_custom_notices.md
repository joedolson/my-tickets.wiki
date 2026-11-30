## Auto-generated Example

```php
add_filter(
   'mt_custom_notices',
    function(
        string $value,
        $cart,
        $mt_gateway
    ) {
        // Your code here.
        return $value;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$value`
- `$cart`
- `$mt_gateway`

## Files

- [src/mt-cart.php:1301](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1301)
```php
apply_filters( 'mt_custom_notices', '', $cart, $mt_gateway )
```



[← All Hooks](Hooks)
