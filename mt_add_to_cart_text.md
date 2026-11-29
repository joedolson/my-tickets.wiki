## Auto-generated Example

```php
add_filter(
   'mt_add_to_cart_text',
    function( string $add_to_cart ) {
        // Your code here.
        return $add_to_cart;
    }
);
```

## Parameters

- *`string`* `$add_to_cart`

## Files

- [src/mt-add-to-cart.php:335](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L335)
```php
apply_filters( 'mt_add_to_cart_text', __( 'Add to Cart', 'my-tickets' ) )
```



[← All Hooks](Hooks)
