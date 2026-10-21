
Filter the legend text for the shipping address fieldset.

## Auto-generated Example

```php
add_filter(
   'mt_address_legend',
    function(
        bool $show_shipping,
        string,
        $context
    ) {
        // Your code here.
        return $show_shipping;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$show_shipping` Whether shipping is being shown already. True if shipping is shown because of ticket or shipping status.
- `string` $context Display context. Default 'input'. Other variable names: `$show_shipping`
- `$context`

## Files

- [src/mt-cart.php:305](https://github.com/joedolson/my-tickets/blob/master/src/mt-cart.php#L305)
```php
apply_filters( 'mt_address_legend', __( 'Shipping Address', 'my-tickets' ), $show_shipping, $context )
```



[← All Hooks](Hooks)
