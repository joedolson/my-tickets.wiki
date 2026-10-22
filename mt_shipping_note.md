
Filter the shipping note text.

## Auto-generated Example

```php
add_filter(
   'mt_shipping_note',
    function(
        string $shipping_note,
        bool $show_shipping,
        string string
    ) {
        // Your code here.
        return $shipping_note;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$shipping_note` The shipping note text.
- *`bool`* `$show_shipping` Whether shipping is being shown already.
- *`string`* `string` $context       Display context. Default 'input'. Other variable names: `$input`

## Files

- [src/mt-cart.php:330](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L330)
```php
apply_filters( 'mt_shipping_note', $shipping_note, $show_shipping, 'input' )
```



[← All Hooks](Hooks)
