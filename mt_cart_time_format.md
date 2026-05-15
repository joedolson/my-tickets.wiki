
Filter the time format used in add to cart and cart.

## Auto-generated Example

```php
add_filter(
   'mt_cart_time_format',
    function( {string} $time_format ) {
        // Your code here.
        return $time_format;
    }
);
```

## Parameters

- *`{string}`* `$time_format` Default from WordPress settings.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:444](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L444)
```php
apply_filters( 'mt_cart_time_format', get_option( 'time_format' ) )
```



[← All Hooks](Hooks)
