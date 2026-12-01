
Filter whether to show the shipping address fields, ignoring other settings.

## Auto-generated Example

```php
add_filter(
   'mt_show_shipping_address',
    function( bool $show ) {
        // Your code here.
        return $show;
    }
);
```

## Parameters

- *`bool`* `$show` Whether to show the shipping address fields despite other settings. Default false.

## Files

- [src/mt-cart.php:318](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L318)
```php
apply_filters( 'mt_show_shipping_address', false )
```



[← All Hooks](Hooks)
