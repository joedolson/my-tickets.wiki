
HTML formatting of purchase date on receipts.

## Auto-generated Example

```php
add_filter(
   'mt_cart_purchase_date',
    function( {string} $format ) {
        // Your code here.
        return $format;
    }
);
```

## Parameters

- *`{string}`* `$format` HTML formatted string with date format placeholders.

## Returns

`{string}` 

## Files

- [src/mt-templating.php:201](https://github.com/joedolson/my-tickets/blob/master/src/mt-templating.php#L201)
```php
apply_filters( 'mt_cart_purchase_date', '<span class="mt-cart-date">' . get_option( 'date_format' ) . '</span><span class="mt-date-separator">, </span><span class="mt-cart-time">' . get_option( 'time_format' ) . '</span>' )
```



[← All Hooks](Hooks)
