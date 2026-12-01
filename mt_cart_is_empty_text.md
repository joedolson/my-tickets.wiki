
Cart is empty text.

## Auto-generated Example

```php
add_filter(
   'mt_cart_is_empty_text',
    function( string $text ) {
        // Your code here.
        return $text;
    }
);
```

## Parameters

- *`string`* `$text` Text indicating cart is empty. Default `<p class="cart-empty">Your cart is currently empty.</p>`.

## Files

- [src/mt-cart.php:1008](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1008)
```php
apply_filters( 'mt_cart_is_empty_text', "<p class='cart-empty'>" . __( 'Your cart is currently empty.', 'my-tickets' ) . '</p>' )
```

- [src/mt-cart.php:1360](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1360)
```php
apply_filters( 'mt_cart_is_empty_text', "<p class='cart-empty'>" . __( 'Your cart is currently empty.', 'my-tickets' ) . '</p>' )
```



[← All Hooks](Hooks)
