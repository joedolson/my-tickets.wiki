## Auto-generated Example

```php
add_filter(
   'mt_cart_datetime',
    function( $option_get_option ) {
        // Your code here.
        return $option_get_option;
    }
);
```

## Parameters

- `$option_get_option`

## Files

- [src/mt-cart.php:1097](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L1097)
```php
apply_filters( 'mt_cart_datetime', get_option( 'date_format' ) . ' @ ' . get_option( 'time_format' ) )
```



[← All Hooks](Hooks)
