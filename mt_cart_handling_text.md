## Auto-generated Example

```php
add_filter(
   'mt_cart_handling_text',
    function(
        $sprintf_handling,
        $current_gate
    ) {
        // Your code here.
        return $sprintf_handling;
    },
    10,
    2
);
```

## Parameters

- `$sprintf_handling`
- `$current_gate`

## Files

- [src/mt-cart.php:851](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L851)
```php
apply_filters( 'mt_cart_handling_text', sprintf( __( 'A handling fee of %s will be applied to this purchase.', 'my-tickets' ), $handling ), $current_gate )
```



[← All Hooks](Hooks)
