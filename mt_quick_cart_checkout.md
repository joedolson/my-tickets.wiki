## Auto-generated Example

```php
add_filter(
   'mt_quick_cart_checkout',
    function( $sprintf_esc_url ) {
        // Your code here.
        return $sprintf_esc_url;
    }
);
```

## Parameters

- `$sprintf_esc_url`

## Files

- [src/mt-shortcodes.php:40](https://github.com/joedolson/my-tickets/blob/master/src/mt-shortcodes.php#L40)
```php
apply_filters( 'mt_quick_cart_checkout', sprintf( __( '<a href="%s">Checkout</a>', 'my-tickets' ), esc_url( $url ) ) )
```



[← All Hooks](Hooks)
