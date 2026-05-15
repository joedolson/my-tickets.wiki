
Filter the date format used in add to cart and cart.

## Auto-generated Example

```php
add_filter(
   'mt_cart_date_format',
    function( {string} $date_format ) {
        // Your code here.
        return $date_format;
    }
);
```

## Parameters

- *`{string}`* `$date_format` Default from WordPress settings.

## Returns

`{string}` 

## Files

- [src/mt-add-to-cart.php:434](https://github.com/joedolson/my-tickets/blob/master/src/mt-add-to-cart.php#L434)
```php
apply_filters( 'mt_cart_date_format', get_option( 'date_format' ) )
```



[← All Hooks](Hooks)
