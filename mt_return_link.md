## Auto-generated Example

```php
add_filter(
   'mt_return_link',
    function( $p_class_return-to-cart_>_sprintf_return_url_p> ) {
        // Your code here.
        return $p_class_return-to-cart_>_sprintf_return_url_p>;
    }
);
```

## Parameters

- `$p_class_return-to-cart_>_sprintf_return_url_p>`

## Files

- [src/mt-cart.php:1191](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1191)
```php
apply_filters( 'mt_return_link', "<p class='return-to-cart'>" . sprintf( __( '<a href="%s">Return to cart</a>', 'my-tickets' ), $return_url ) . '</p>' )
```



[← All Hooks](Hooks)
